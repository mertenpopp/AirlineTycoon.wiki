

#include "BotPlaner.h"

#include "BotHelper.h"
#include "compat_global.h"
#include "compat_misc.h"
#include "GameMechanic.h"

#include <array>
#include <iostream>

// #define PRINT_DETAIL 1
// #define PRINT_OVERALL 1

int kNumToAdd = 99;
int kNumToRemove = 3;
int kTempStart = 1000;
int kTempStep = 100;
extern const int kScheduleForNextDays;

inline int pathLength(const Graph &g, int start) {
    int n = g.nodeState[start].nextNode;
    int num = 0;
    while (n != -1) {
        num++;
        n = g.nodeState[n].nextNode;
    }
    return num;
}

inline bool SA_accept(int diff, double temperature, int rand) {
    if (diff > 0) {
        return true;
    }
    auto probability = static_cast<int>(std::round(100 * exp(diff / temperature)));
    return rand <= probability;
}

void BotPlaner::savePath(int planeIdx, std::vector<int> &path) const {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];
    int n = g.nodeState[planeIdx].nextNode;
    path.clear();
    while (n != -1) {
        path.push_back(n);
        n = g.nodeState[n].nextNode;
    }
}

void BotPlaner::restorePath(int planeIdx, const std::vector<int> &path) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];
    for (int n : path) {
        algo2InsertNode(g, planeIdx, n);
    }
}

void BotPlaner::killPath(int planeIdx) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

    int n = g.nodeState[planeIdx].nextNode;
    g.nodeState[planeIdx].nextNode = -1;
    while (n != -1) {
        const auto &curInfo = g.nodeInfo[n];
        int nextNode = g.nodeState[n].nextNode;

        mJobList[curInfo.jobIdx].assignedtoPlaneIdx = -1;

        g.nodeState[n].cameFrom = -1;
        g.nodeState[n].nextNode = -1;

        n = nextNode;
    }

    planeState.currentPremium = 0;
    planeState.currentCost = 0;
    planeState.currentNode = planeIdx;
    planeState.currentTime = g.nodeState[planeIdx].startTime;
    planeState.numNodes = 0;
}

void BotPlaner::printNodeInfo(const Graph &g, int nodeIdx) const {
    (void)g;
    (void)nodeIdx;
#ifdef PRINT_DETAIL
    const auto &curInfo = g.nodeInfo[nodeIdx];
    const auto &curState = g.nodeState[nodeIdx];
    if (nodeIdx < g.nPlanes) {
        auto &qPlaneState = mPlaneStates[nodeIdx];
        const auto &qPlane = qPlanes[qPlaneState.planeId];
        hprintf("Node %d is start for plane %s, available %s %d", nodeIdx, (LPCTSTR)qPlane.Name, (LPCTSTR)Helper::getWeekday(qPlaneState.availTime.getDate()),
                qPlaneState.availTime.getHour());
    } else {
        const auto &qJob = mJobList[curInfo.jobIdx];
        if (qJob.assignedtoPlaneIdx != -1) {
            auto &qPlaneState = mPlaneStates[qJob.assignedtoPlaneIdx];
            const auto &qPlane = qPlanes[qPlaneState.planeId];
            hprintf("Node %d is job %s scheduled for plane %s (starting %s %d)", nodeIdx, Helper::getJobName(qJob.auftrag).c_str(), (LPCTSTR)qPlane.Name,
                    (LPCTSTR)Helper::getWeekday(curState.startTime.getDate()), curState.startTime.getHour());
        } else {
            hprintf("Node %d is job %s (unscheduled)", nodeIdx, Helper::getJobName(qJob.auftrag).c_str());
        }
    }
#endif
}

bool BotPlaner::algo2ShiftLeft(Graph &g, int nodeToShift, int shiftT, bool commit) {
    if (shiftT <= 0) {
        return false;
    }
    int currentNode = nodeToShift;
    auto currentTime = g.nodeState[currentNode].startTime - shiftT;

    while (true) {
        auto &curState = g.nodeState[currentNode];
        const auto &curInfo = g.nodeInfo[currentNode];

        /* check if we can shift this node */
        if (currentNode < g.nPlanes) {
            assert(!commit);
            return false;
        }
        if (currentTime.getDate() < curInfo.earliest) {
            assert(!commit);
            return false;
        }

        /* shift node */
        if (commit) {
            curState.startTime = currentTime;
        }

        int prevNode = curState.cameFrom;
        if (prevNode == -1) {
            break;
        }

        /* calculate new start time of previous node */
        currentTime -= g.adjMatrix[prevNode][currentNode].duration;
        currentTime -= g.nodeInfo[prevNode].duration;

        /* check if we have to move previous node as well */
        if (currentTime >= g.nodeState[prevNode].startTime) {
            break;
        }

        currentNode = prevNode;
    }
    return true;
}

bool BotPlaner::algo2ShiftRight(Graph &g, int nodeToShift, int shiftT, bool commit) {
    if (shiftT <= 0) {
        return false;
    }
    int currentNode = nodeToShift;
    auto currentTime = g.nodeState[currentNode].startTime + shiftT;

    while (true) {
        auto &curState = g.nodeState[currentNode];
        const auto &curInfo = g.nodeInfo[currentNode];

        /* check if we can shift this node */
        if (currentTime.getDate() > Sim.Date + kScheduleForNextDays) {
            assert(!commit);
            return false;
        }
        if (currentTime.getDate() > curInfo.latest) {
            assert(!commit);
            return false;
        }

        /* shift node */
        if (commit) {
            curState.startTime = currentTime;
        }

        int nextNode = curState.nextNode;
        if (nextNode == -1) {
            break;
        }
        auto &nextState = g.nodeState[nextNode];

        /* calculate new start time of next node */
        currentTime += curInfo.duration;
        currentTime += g.adjMatrix[currentNode][nextNode].duration;
        assert(g.adjMatrix[currentNode][nextNode].duration >= 0);

        /* check if we have to move next node as well */
        if (currentTime <= nextState.startTime) {
            break;
        }

        currentNode = nextNode;
    }
    return true;
}

bool BotPlaner::algo2MakeRoom(Graph &g, int nodeToMoveLeft, int nodeToMoveRight) {
    assert(nodeToMoveLeft >= g.nPlanes || nodeToMoveRight >= g.nPlanes);

    int shiftLeft = 1;
    int shiftRight = 1;
    if (nodeToMoveLeft >= g.nPlanes) {
        while (shiftLeft < 24 && algo2ShiftLeft(g, nodeToMoveLeft, shiftLeft, false)) {
            shiftLeft++;
        }
    }
    if (nodeToMoveRight >= g.nPlanes) {
        while (shiftRight < 24 && algo2ShiftRight(g, nodeToMoveRight, shiftRight, false)) {
            shiftRight++;
        }
    }
    if (shiftLeft == 1 && shiftRight == 1) {
        return false;
    }

#ifdef PRINT_DETAIL
    if (nodeToMoveLeft >= g.nPlanes && nodeToMoveRight >= g.nPlanes) {
        const auto &prevJob = mJobList[g.nodeInfo[nodeToMoveLeft].jobIdx].auftrag;
        const auto &job = mJobList[g.nodeInfo[nodeToMoveRight].jobIdx].auftrag;
        std::cout << "Make room between " << Helper::getJobName(prevJob).c_str() << " and " << Helper::getJobName(job).c_str() << std::endl;
    } else if (nodeToMoveLeft >= g.nPlanes) {
        const auto &prevJob = mJobList[g.nodeInfo[nodeToMoveLeft].jobIdx].auftrag;
        std::cout << "Make room after " << Helper::getJobName(prevJob).c_str() << std::endl;
    } else {
        const auto &job = mJobList[g.nodeInfo[nodeToMoveRight].jobIdx].auftrag;
        std::cout << "Make room before " << Helper::getJobName(job).c_str() << std::endl;
    }
    std::cout << "Maximum shift: " << shiftLeft - 1 << ", " << shiftRight - 1 << std::endl;
#endif

    algo2ShiftLeft(g, nodeToMoveLeft, shiftLeft - 1, true);
    algo2ShiftRight(g, nodeToMoveRight, shiftRight - 1, true);
    return true;
}

void BotPlaner::algo2ApplySolutionToGraph() {
    for (int p = 0; p < mPlaneStates.size(); p++) {
        auto &qPlaneState = mPlaneStates[p];
        const auto &qPlane = qPlanes[qPlaneState.planeId];
        auto &g = mGraphs[qPlaneState.planeTypeId];
        const auto &qFlightPlan = qPlane.Flugplan.Flug;

        qPlaneState.currentNode = p;

        int autoFlightDuration = -1;
        for (int d = 0; d < qFlightPlan.AnzEntries(); d++) {
            const auto &qFPE = qFlightPlan[d];
            if (qFPE.ObjectType <= 0) {
                break;
            }

            auto planeTime = PlaneTime{qFPE.Startdate, qFPE.Startzeit};
            if (planeTime < qPlaneState.availTime) {
                continue;
            }

            if (qFPE.Okay != 0) {
                redprintf("BotPlaner::algo2ApplySolutionToGraph(): Not scheduled correctly, skipping: %ld", qFPE.ObjectId);
                continue;
            }

            if (qFPE.ObjectType == 2) {
                auto it = mExistingJobsById.find(qFPE.ObjectId);
                if (it == mExistingJobsById.end()) {
                    redprintf("BotPlaner::algo2ApplySolutionToGraph(): Unknown job in flight plan: %ld", qFPE.ObjectId);
                    continue;
                }
                int currentNode = qPlaneState.currentNode;
                int nextNode = it->second + g.nPlanes;

                /* check duration of any previous automatic flight */
                if (autoFlightDuration != -1 && autoFlightDuration != g.adjMatrix[currentNode][nextNode].duration) {
                    redprintf("BotPlaner::algo2ApplySolutionToGraph(): Duration of automatic flight does not match before FPE: %ld", qFPE.ObjectId);
                }

                qPlaneState.currentTime = planeTime;
                if (autoFlightDuration != -1) {
                    qPlaneState.currentTime -= autoFlightDuration;
                }
                algo2InsertNode(g, p, nextNode);

                autoFlightDuration = -1;
            } else if (qFPE.ObjectType == 3) {
                assert(autoFlightDuration == -1);
                autoFlightDuration = 24 * (qFPE.Landedate - qFPE.Startdate) + (qFPE.Landezeit - qFPE.Startzeit);
                autoFlightDuration += kDurationExtra;
            } /* TODO: Fracht */
        }
    }
}

void BotPlaner::algo2GenSolutionsFromGraph(int planeIdx) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

    planeState.currentSolution = {planeState.currentPremium - planeState.currentCost};
    auto &qJobList = planeState.currentSolution.jobs;

    int node = g.nodeState[planeIdx].nextNode;
    while (node != -1) {
        int jobIdx = g.nodeInfo[node].jobIdx;
        assert(planeIdx == mJobList[jobIdx].assignedtoPlaneIdx);

        qJobList.emplace_front(jobIdx, g.nodeState[node].startTime, g.nodeState[node].startTime + g.nodeInfo[node].duration);
        printNodeInfo(g, node);

        node = g.nodeState[node].nextNode;
    }
}

int BotPlaner::algo2FindNext(const Graph &g, PlaneState &planeState, int choice) const {
    auto currentNode = planeState.currentNode;
    const auto &curInfo = g.nodeInfo[currentNode];

#ifdef PRINT_DETAIL
    std::cout << "algo2FindNext(): planeState.currentNode = ";
    printNodeInfo(g, planeState.currentNode);
    std::cout << "algo2FindNext(): planeState.currentTime = " << Helper::getWeekday(planeState.currentTime.getDate()) << planeState.currentTime.getHour()
              << std::endl;
#endif

    /* determine next node for plane */
    int iter = 0;
    int outIdx = -1;
    while (iter < curInfo.bestNeighbors.size()) {
        outIdx = (iter + choice) % curInfo.bestNeighbors.size();
        int nextNode = curInfo.bestNeighbors[outIdx];
        assert(nextNode >= g.nPlanes && nextNode < g.nNodes);
        const auto &nextInfo = g.nodeInfo[nextNode];

#ifdef PRINT_DETAIL
        std::cout << std::endl;
        std::cout << "??? Now examining node: ";
        printNodeInfo(g, nextNode);
#endif

        int jobIdx = nextInfo.jobIdx;
        if (mJobList[jobIdx].assignedtoPlaneIdx != -1) {
            iter++;
#ifdef PRINT_DETAIL
            std::cout << "??? Already assigned to plane " << mJobList[jobIdx].assignedtoPlaneIdx << std::endl;
#endif
            continue; /* job already assigned */
        }

        auto tEarliest = planeState.currentTime + g.adjMatrix[currentNode][nextNode].duration;
#ifdef PRINT_DETAIL
        std::cout << "??? tEarliest = " << Helper::getWeekday(tEarliest.getDate()) << tEarliest.getHour() << std::endl;
#endif
        if (tEarliest.getDate() > nextInfo.latest) {
            iter++;
#ifdef PRINT_DETAIL
            std::cout << "??? we are too late" << std::endl;
#endif
            continue; /* we are too late */
        }

        if (tEarliest.getDate() < nextInfo.earliest) {
            tEarliest.setDate(nextInfo.earliest);
        }

#ifdef PRINT_DETAIL
        std::cout << "??? tEarliest (job not before) = " << Helper::getWeekday(tEarliest.getDate()) << tEarliest.getHour() << std::endl;
#endif

        /* if the current node already has a successor, then we need to check
         * whether the new node can be inserted inbetween.
         * We must not shift it by even one 1 hour since the makeRoom function
         * already pushed everything as far back as possible. */
        int overnextNode = g.nodeState[currentNode].nextNode;
        if (overnextNode != -1) {
            auto tEarliestOvernext = tEarliest + nextInfo.duration;
            int duration = g.adjMatrix[nextNode][overnextNode].duration;
            tEarliestOvernext += duration;
#ifdef PRINT_DETAIL
            std::cout << "??? overnextNode = ";
            printNodeInfo(g, overnextNode);
            std::cout << "??? tEarliestOvernext = " << Helper::getWeekday(tEarliestOvernext.getDate()) << tEarliestOvernext.getHour() << std::endl;
            std::cout << "??? duration = " << duration << std::endl;
#endif
            if (duration < 0 || tEarliestOvernext > g.nodeState[overnextNode].startTime) {
                iter++;
#ifdef PRINT_DETAIL
                std::cout << "??? no room for auto flight to next node" << std::endl;
#endif
                continue; /* no room */
            }
        }
        break;
    }
    if (iter == curInfo.bestNeighbors.size()) {
        return -1;
    }

#ifdef PRINT_DETAIL
    std::cout << "??? Select node: " << curInfo.bestNeighbors[outIdx] << std::endl << std::endl;
    printNodeInfo(g, curInfo.bestNeighbors[outIdx]);
#endif
    return curInfo.bestNeighbors[outIdx];
}

void BotPlaner::algo2InsertNode(Graph &g, int planeIdx, int nextNode) {
    assert(nextNode >= g.nPlanes && nextNode < g.nNodes);

    auto &qPlaneState = mPlaneStates[planeIdx];
    auto currentNode = qPlaneState.currentNode;
    const auto &nextInfo = g.nodeInfo[nextNode];
        
    /* edge */
    qPlaneState.currentCost += g.adjMatrix[currentNode][nextNode].cost;
    qPlaneState.currentTime += g.adjMatrix[currentNode][nextNode].duration;
    assert(g.adjMatrix[currentNode][nextNode].duration >= 0);

    /* job premium */
    qPlaneState.currentPremium += nextInfo.premium;

    /* job duration */
    if (qPlaneState.currentTime.getDate() < nextInfo.earliest) {
        qPlaneState.currentTime.setDate(nextInfo.earliest);
    }
    g.nodeState[nextNode].startTime = qPlaneState.currentTime;
    qPlaneState.currentTime += nextInfo.duration;

    /* assign job */
    assert(mJobList[nextInfo.jobIdx].assignedtoPlaneIdx == -1);
    mJobList[nextInfo.jobIdx].assignedtoPlaneIdx = planeIdx;

    /* did current already have a successor? This will now become the overnext node */
    int overnextNode = g.nodeState[currentNode].nextNode;
    if (overnextNode != -1) {
        g.nodeState[nextNode].nextNode = overnextNode;
        g.nodeState[overnextNode].cameFrom = nextNode;

        /* re-calc edge cost */
        qPlaneState.currentCost -= g.adjMatrix[currentNode][overnextNode].cost;
        assert(g.adjMatrix[currentNode][overnextNode].duration >= 0);
        qPlaneState.currentCost += g.adjMatrix[nextNode][overnextNode].cost;
        assert(g.adjMatrix[nextNode][overnextNode].duration >= 0);
    }

#ifdef PRINT_DETAIL
    if (overnextNode != -1) {
        std::cout << ">>> Node " << nextNode << " is inserted after " << currentNode << " and before " << overnextNode << std::endl;
    } else {
        std::cout << ">>> Node " << nextNode << " is inserted after " << currentNode << " and is the last node" << std::endl;
    }
    printNodeInfo(g, currentNode);
    printNodeInfo(g, nextNode);
    if (overnextNode != -1) {
        printNodeInfo(g, overnextNode);
    }
#endif

    g.nodeState[currentNode].nextNode = nextNode;
    g.nodeState[nextNode].cameFrom = currentNode;

    qPlaneState.currentNode = nextNode;
    qPlaneState.numNodes++;
    assert(pathLength(g, planeIdx) == qPlaneState.numNodes);

#ifdef PRINT_DETAIL
    std::cout << ">>> currentPremium: " << qPlaneState.currentPremium << std::endl;
    std::cout << ">>> currentCost: " << qPlaneState.currentCost << std::endl;
    std::cout << ">>> currentTime: " << Helper::getWeekday(qPlaneState.currentTime.getDate()) << qPlaneState.currentTime.getHour() << std::endl;
    std::cout << std::endl;
#endif
}

void BotPlaner::algo2RemoveNode(Graph &g, int planeIdx, int currentNode) {
    assert(currentNode >= g.nPlanes && currentNode < g.nNodes);

    auto &qPlaneState = mPlaneStates[planeIdx];
    const auto &curInfo = g.nodeInfo[currentNode];

    /* go one node back */
    int prevNode = g.nodeState[currentNode].cameFrom;
    assert(prevNode >= 0);

    /* job premium */
    qPlaneState.currentPremium -= curInfo.premium;

    /* edge cost */
    qPlaneState.currentCost -= g.adjMatrix[prevNode][currentNode].cost;
    assert(g.adjMatrix[prevNode][currentNode].duration >= 0);

    /* when was plane available? */
    qPlaneState.currentTime = g.nodeState[prevNode].startTime;
    qPlaneState.currentTime += g.nodeInfo[prevNode].duration;

    /* unassign job */
    assert(mJobList[curInfo.jobIdx].assignedtoPlaneIdx != -1);
    mJobList[curInfo.jobIdx].assignedtoPlaneIdx = -1;

    qPlaneState.currentNode = prevNode;
    qPlaneState.numNodes--;
    assert(qPlaneState.numNodes >= 0);

    /* link next node to previous node */
    int nextNode = g.nodeState[currentNode].nextNode;
    if (nextNode != -1) {
        g.nodeState[prevNode].nextNode = nextNode;
        g.nodeState[nextNode].cameFrom = prevNode;

        /* re-calc edge cost */
        qPlaneState.currentCost -= g.adjMatrix[currentNode][nextNode].cost;
        assert(g.adjMatrix[currentNode][nextNode].duration >= 0);
        qPlaneState.currentCost += g.adjMatrix[prevNode][nextNode].cost;
        assert(g.adjMatrix[prevNode][nextNode].duration >= 0);
    } else {
        g.nodeState[prevNode].nextNode = -1;
    }

    /* unlink current node */
    g.nodeState[currentNode].cameFrom = -1;
    g.nodeState[currentNode].nextNode = -1;

    assert(pathLength(g, planeIdx) == qPlaneState.numNodes);

#ifdef PRINT_DETAIL
    if (nextNode != -1) {
        std::cout << "<<< Node " << currentNode << " is removed. Was after " << prevNode << " and before " << nextNode << std::endl;
    } else {
        std::cout << "<<< Node " << currentNode << " is removed. Was after " << prevNode << " and is the last node" << std::endl;
    }
    printNodeInfo(g, prevNode);
    printNodeInfo(g, currentNode);
    if (nextNode != -1) {
        printNodeInfo(g, nextNode);
    }
#endif
}

int BotPlaner::algo2RunForPlaneRemove(int planeIdx, int temperature, int numToRemove) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

#ifdef PRINT_OVERALL
    std::cout << "****************************************" << std::endl;
    std::cout << "Plane:  " << qPlanes[planeState.planeId].Name.c_str() << std::endl;
    std::cout << "qPlaneState.numNodes " << planeState.numNodes << std::endl;
    algo2GenSolutionsFromGraph(planeIdx);
    GameMechanic::killFlightPlanFrom(qPlayer, planeState.planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());
    applySolutionForPlane(planeState.planeId, planeState.currentSolution);
    Helper::checkPlaneSchedule(qPlayer, qPlanes[planeState.planeId], false);
#endif

    /* remove some nodes */
    int nRemoved = 0;
    for (int pass = 0; pass < numToRemove; pass++) {
        int worstNode = -1;
        int worstGain = INT_MAX;

        int prevNode = planeIdx;
        int currentNode = g.nodeState[prevNode].nextNode;
        while (currentNode != -1) {
            assert(g.adjMatrix[prevNode][currentNode].duration >= 0);

            int jobIdx = g.nodeInfo[currentNode].jobIdx;
            if (!mJobList[jobIdx].wasTaken()) {
                int gain = g.nodeInfo[currentNode].premium - g.adjMatrix[prevNode][currentNode].cost;
                if (gain < worstGain) {
                    worstGain = gain;
                    worstNode = currentNode;
                }
            }

            prevNode = currentNode;
            currentNode = g.nodeState[currentNode].nextNode;
        }

        if (worstNode != -1) {
            algo2RemoveNode(g, planeIdx, worstNode);
            nRemoved++;
        }
    }

    int newGain = planeState.currentPremium - planeState.currentCost;
    return nRemoved;
}

int BotPlaner::algo2RunForPlaneAdd(int planeIdx, int temperature, int numToAdd, int choice) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

    /* try to insert new nodes */
#ifdef PRINT_OVERALL
    std::cout << "Trying to insert" << std::endl;
#endif
    int nScheduled = 0;
    for (int pass = 0; pass < numToAdd; pass++) {
        /* make room after random node */
        if (planeState.numNodes > 0) {
            int whereToInsert = getRandInt(0, planeState.numNodes);
            int nodeToMoveLeft = planeIdx;
            while (whereToInsert > 0) {
                whereToInsert--;
                nodeToMoveLeft = g.nodeState[nodeToMoveLeft].nextNode;
            }

            bool success = algo2MakeRoom(g, nodeToMoveLeft, g.nodeState[nodeToMoveLeft].nextNode);

#ifdef PRINT_OVERALL
            if (!success) {
                std::cout << "MakeRoom failed" << std::endl;
            } else {
                std::cout << "MakeRoom success!" << std::endl;
                algo2GenSolutionsFromGraph(planeIdx);
                GameMechanic::killFlightPlanFrom(qPlayer, planeState.planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());
                applySolutionForPlane(planeState.planeId, planeState.currentSolution);
                Helper::checkPlaneSchedule(qPlayer, qPlanes[planeState.planeId], false);
            }
#endif

            if (!success) {
                continue;
            }

            planeState.currentNode = nodeToMoveLeft;
        }

        /* when is the plane available */
        int currentNode = planeState.currentNode;
        planeState.currentTime = g.nodeState[currentNode].startTime;
        planeState.currentTime += g.nodeInfo[currentNode].duration;
        if (planeState.currentTime < planeState.availTime) {
            planeState.currentTime = planeState.availTime;
        }
#ifdef PRINT_OVERALL
        std::cout << "planeState.currentNode " << planeState.currentNode << std::endl;
        std::cout << "g.nodeState[currentNode].startTime " << Helper::getWeekday(g.nodeState[currentNode].startTime.getDate())
                  << g.nodeState[currentNode].startTime.getHour() << std::endl;
        std::cout << "g.nodeInfo[currentNode].duration " << g.nodeInfo[currentNode].duration << std::endl;
        std::cout << "planeState.currentTime " << Helper::getWeekday(planeState.currentTime.getDate()) << planeState.currentTime.getHour() << std::endl;
#endif

        if (planeState.currentTime.getDate() > Sim.Date + kScheduleForNextDays) {
            continue;
        }

        int nextNode = algo2FindNext(g, planeState, choice); // TODO: Randomize choice
        if (nextNode != -1) {
            algo2InsertNode(g, planeIdx, nextNode);
            nScheduled++;
#ifdef PRINT_OVERALL
            algo2GenSolutionsFromGraph(planeIdx);
            GameMechanic::killFlightPlanFrom(qPlayer, planeState.planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());
            applySolutionForPlane(planeState.planeId, planeState.currentSolution);
            Helper::checkPlaneSchedule(qPlayer, qPlanes[planeState.planeId], false);
#endif
        }
    }

    return nScheduled;
}

std::pair<int, int> BotPlaner::algo2() {
    for (auto &g : mGraphs) {
        for (int n = 0; n < g.nPlanes; n++) {
            g.nodeState[n].startTime = mPlaneStates[n].availTime;
            g.nodeState[n].cameFrom = -1;
            g.nodeState[n].nextNode = -1;
        }
    }

    /* apply existing solution to graph and plane state */
    int nOverallScheduled = 0;
    int overallBestGain = allPlaneGain();
    std::vector<std::vector<int>> overallBestPath(mPlaneStates.size());
    algo2ApplySolutionToGraph();
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        savePath(planeIdx, overallBestPath[planeIdx]);
    }

    /* current best */
    int nCurrentScheduled = 0;
    int currentBestGain = allPlaneGain();
    std::vector<std::vector<int>> currentBestPath(mPlaneStates.size());
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        savePath(planeIdx, currentBestPath[planeIdx]);
    }

    /* main algo */
    int temperature = kTempStart;
    while (temperature > 0) {
        int iterScheduled = 0;
        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            iterScheduled += algo2RunForPlaneRemove(planeIdx, temperature, kNumToRemove);
        }

        for (int i = 0; i < kNumToAdd; i++) {
            int added = 0;
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                added += algo2RunForPlaneAdd(planeIdx, temperature, 1, getRandInt(0, 3));
            }
            if (added == 0) {
                break;
            }
            iterScheduled += added;
        }

        int iterGain = allPlaneGain();
        if (!SA_accept(iterGain, temperature, getRandInt(1, 100))) {
            /* roll back */
#ifdef PRINT_OVERALL
            std::cout << "Gains is too low (" << diff << "), rolling back" << std::endl;
#endif
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                killPath(planeIdx);
            }
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                restorePath(planeIdx, currentBestPath[planeIdx]);
            }
#ifdef PRINT_OVERALL
            std::cout << "Gains is too low, rolled back" << std::endl;
            algo2GenSolutionsFromGraph(planeIdx);
            GameMechanic::killFlightPlanFrom(qPlayer, planeState.planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());
            applySolutionForPlane(planeState.planeId, planeState.currentSolution);
            Helper::checkPlaneSchedule(qPlayer, qPlanes[planeState.planeId], false);
#endif
            continue;
        }

        //if (iterGain > currentBestGain) {
            currentBestGain = iterGain;
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                savePath(planeIdx, currentBestPath[planeIdx]);
            }
            //std::cout << temperature << ", " << currentBestGain << std::endl;
        //}

        if (iterGain > overallBestGain) {
            int test = 0;
            overallBestGain = iterGain;
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                savePath(planeIdx, overallBestPath[planeIdx]);
                test += mPlaneStates[planeIdx].currentPremium - mPlaneStates[planeIdx].currentCost;
            }
            assert(test == overallBestGain);
        }

        temperature -= kTempStep;
#ifdef PRINT_OVERALL
        hprintf("Scheduled %d jobs and improved gain in total by %d", nTotalScheduled, totalGain);
#endif
    }

    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        killPath(planeIdx);
    }

    /* generate solution */
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        restorePath(planeIdx, overallBestPath[planeIdx]);
        algo2GenSolutionsFromGraph(planeIdx);
    }

    return {nOverallScheduled, overallBestGain};
}

#include "BotPlaner.h"

#include "BotHelper.h"
#include "compat_global.h"
#include "compat_misc.h"
#include "GameMechanic.h"

#include <algorithm>
#include <chrono>
#include <iostream>
#include <unordered_map>

// #define PRINT_DETAIL 1
#define PRINT_OVERALL 1

const int kAvailTimeExtra = 2;
const int kDurationExtra = 1;
const int kScheduleForNextDays = 4;
static const bool kCanDropJobs = false;

static bool canFlyThisJob(const CAuftrag &job, const CPlane &plane) { return (job.Personen <= plane.ptPassagiere && job.FitsInPlane(plane)); }

static SLONG getPremiumEmptyFlight(const CPlane *qPlane, SLONG VonCity, SLONG NachCity) {
    return (qPlane->ptPassagiere * Cities.CalcDistance(VonCity, NachCity) / 1000 / 40);
}

BotPlaner::BotPlaner(PLAYER &player, const CPlanes &planes, JobOwner jobOwner, std::vector<int> intJobSource)
    : qPlayer(player), mJobOwner(jobOwner), mIntJobSource(std::move(intJobSource)), qPlanes(planes) {
    if (jobOwner == JobOwner::International) {
        for (const auto &i : mIntJobSource) {
            if (i < 0 || i >= AuslandsAuftraege.size()) {
                redprintf("BotPlaner::BotPlaner(): Invalid intJobSource given: %d", i);
                mJobOwner = JobOwner::Backlog;
            }
        }
        if (mIntJobSource.empty()) {
            redprintf("BotPlaner::BotPlaner(): No intJobSource given.");
            mJobOwner = JobOwner::Backlog;
        }
    } else if (jobOwner == JobOwner::InternationalFreight) {
        for (const auto &i : mIntJobSource) {
            if (i < 0 || i >= AuslandsFrachten.size()) {
                redprintf("BotPlaner::BotPlaner(): Invalid intJobSource given.");
                mJobOwner = JobOwner::BacklogFreight;
            }
        }
        if (mIntJobSource.empty()) {
            redprintf("BotPlaner::BotPlaner(): No intJobSource given.");
            mJobOwner = JobOwner::BacklogFreight;
        }
    } else {
        if (!mIntJobSource.empty()) {
            redprintf("BotPlaner::BotPlaner(): intJobSource does not need to be given for this job source.");
        }
    }
}

void BotPlaner::printGraph(const std::vector<PlaneState> &planeStates, const std::vector<FlightJob> &list, const Graph &g) {
    std::cout << "digraph G {" << std::endl;
    for (int i = 0; i < g.nNodes; i++) {
        auto &curInfo = g.nodeInfo[i];

        std::cout << "node" << i << " [";
        if (i >= g.nPlanes) {
            auto &job = list[i - g.nPlanes].auftrag;
            std::cout << "label=\"" << (LPCTSTR)Cities[job.VonCity].Kuerzel << " => " << (LPCTSTR)Cities[job.NachCity].Kuerzel << "\\n";
            // std::cout << "(" << job.Personen  << ", " << CalcDistance(job.VonCity, job.NachCity);
            // std::cout << ", P: " << job.Praemie << " $, F: " << job.Strafe << " $)\\n";
            std::cout << "earning " << curInfo.premium << " $, " << curInfo.duration << " hours\\n";
            std::cout << "earliest: " << Helper::getWeekday(curInfo.earliest) << ", latest " << Helper::getWeekday(curInfo.latest) << "\\n";
            std::cout << "\"";
        } else {
            const auto &planeState = planeStates[i];
            const auto &qPlane = qPlanes[planeState.planeId];
            std::cout << "label=\"start for " << qPlane.Name << "\",shape=Mdiamond";
        }
        std::cout << "];" << std::endl;
    }
    for (int i = 0; i < g.nNodes; i++) {
        auto &curInfo = g.nodeInfo[i];
        for (int j = 0; j < g.nNodes; j++) {
            if (g.adjMatrix[i][j].cost < 0) {
                continue;
            }
            std::cout << "node" << i << " -> "
                      << "node" << j << " [";
            std::cout << "label=\"" << g.adjMatrix[i][j].cost << " $, " << g.adjMatrix[i][j].duration << " h\"";
            for (int n = 0; n < 3 && n < curInfo.bestNeighbors.size(); n++) {
                if (curInfo.bestNeighbors[n] == j) {
                    std::cout << ", penwidth=" << (8 - 2 * n);
                    break;
                }
            }
            std::cout << "];" << std::endl;
        }
    }
    std::cout << "}" << std::endl;
}

void BotPlaner::collectAllFlightJobs(const std::vector<int> &planeIds) {
    mJobList.clear();
    std::vector<JobSource> sources;
    if (mJobOwner == JobOwner::TravelAgency) {
        sources.emplace_back(&ReisebueroAuftraege, mJobOwner);
    } else if (mJobOwner == JobOwner::LastMinute) {
        sources.emplace_back(&LastMinuteAuftraege, mJobOwner);
    } else if (mJobOwner == JobOwner::Freight) {
        sources.emplace_back(&gFrachten, mJobOwner);
    } else if (mJobOwner == JobOwner::International) {
        for (const auto &i : mIntJobSource) {
            sources.emplace_back(&AuslandsAuftraege[i], mJobOwner);
            sources.back().sourceId = i;
        }
    } else if (mJobOwner == JobOwner::InternationalFreight) {
        for (const auto &i : mIntJobSource) {
            sources.emplace_back(&AuslandsFrachten[i], mJobOwner);
            sources.back().sourceId = i;
        }
    }

    /* jobs already in planer */
    sources.emplace_back(&qPlayer.Auftraege, JobOwner::Backlog);

    /* freight jobs already in planer */
    sources.emplace_back(&qPlayer.Frachten, JobOwner::BacklogFreight);

    /* create list of open jobs */
    for (const auto &source : sources) {
        for (int i = 0; source.jobs && i < source.jobs->AnzEntries(); i++) {
            if (source.jobs->IsInAlbum(i) == 0) {
                continue;
            }
            const auto &job = source.jobs->at(i);
            if (job.InPlan != 0 || job.Praemie < 0) {
                continue;
            }
            if (job.Date <= Sim.Date + kScheduleForNextDays) {
                mJobList.emplace_back(source.jobs->GetIdFromIndex(i), source.sourceId, job, source.owner);
            }
        }
        /* job source B: Freight */
        for (int i = 0; source.freight && i < source.freight->AnzEntries(); i++) {
            if (source.freight->IsInAlbum(i) == 0) {
                continue;
            }
            const auto &job = source.freight->at(i);
            if (job.InPlan != 0 || job.Praemie < 0) {
                continue;
            }
            if (job.Date <= Sim.Date + kScheduleForNextDays) {
                // jobList.emplace_back(source.jobs->GetIdFromIndex(i), source.sourceId, job, source.owner);
            }
        }
    }

    /* add jobs that will be re-planned */
    for (auto i : planeIds) {
        const auto &qFlightPlan = qPlanes[i].Flugplan.Flug;
        for (int c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
            const auto &qFPE = qFlightPlan[c];
            if (PlaneTime{qFPE.Startdate, qFPE.Startzeit} < mScheduleFromTime) {
                continue;
            }
            if (qFPE.ObjectType == 2) {
                mJobList.emplace_back(qFPE.ObjectId, -1, qPlayer.Auftraege[qFPE.ObjectId], JobOwner::Planned);
            }
            // TODO: JobOwner::PlannedFreight
        }
    }

    /* sort list of jobs */
    std::sort(mJobList.begin(), mJobList.end(), [](const FlightJob &a, const FlightJob &b) {
        if (kCanDropJobs) {
            return (a.auftrag.Praemie + (a.wasTaken() ? a.auftrag.Strafe : 0)) > (b.auftrag.Praemie + (b.wasTaken() ? b.auftrag.Strafe : 0));
        }
        if (a.wasTaken() != b.wasTaken()) {
            return a.wasTaken();
        }
        return a.auftrag.Praemie > b.auftrag.Praemie;
    });

    for (int i = 0; i < mJobList.size(); i++) {
        if (mJobList[i].owner == JobOwner::Planned || mJobList[i].owner == JobOwner::PlannedFreight) {
            mExistingJobsById[mJobList[i].id] = i;
        }
    }
}

void BotPlaner::findPlaneTypes() {
    int nPlaneTypes = 0;
    std::unordered_map<int, int> mapOldType2NewType;
    for (auto &planeState : mPlaneStates) {
        const auto &qPlane = qPlanes[planeState.planeId];
        if (qPlane.TypeId == -1) {
            planeState.planeTypeId = nPlaneTypes++;
            mPlaneTypeToPlane.push_back(&qPlane);
            continue;
        }
        if (mapOldType2NewType.end() == mapOldType2NewType.find(qPlane.TypeId)) {
            mapOldType2NewType[qPlane.TypeId] = nPlaneTypes++;
            mPlaneTypeToPlane.push_back(&qPlane);
        }
        planeState.planeTypeId = mapOldType2NewType[qPlane.TypeId];
    }
    assert(mPlaneTypeToPlane.size() == nPlaneTypes);

#ifdef PRINT_DETAIL
    std::cout << "There are " << mPlaneStates.size() << " planes of " << mPlaneTypeToPlane.size() << " types" << std::endl;
#endif
}

std::vector<Graph> BotPlaner::prepareGraph() {
    int nPlanes = mPlaneStates.size();
    int nPlaneTypes = mPlaneTypeToPlane.size();

    /* prepare graph */
    std::vector<Graph> graphs(nPlaneTypes, Graph(nPlanes, mJobList.size()));
    for (int pt = 0; pt < nPlaneTypes; pt++) {
        auto &g = graphs[pt];
        const auto *plane = mPlaneTypeToPlane[pt];

        /* nodes */
        for (int i = 0; i < g.nNodes; i++) {
            auto &qNodeInfo = g.nodeInfo[i];

            if (i >= nPlanes && canFlyThisJob(mJobList[i - nPlanes].auftrag, *plane)) {
                auto &job = mJobList[i - nPlanes].auftrag;
                const auto *plane = mPlaneTypeToPlane[pt];
                qNodeInfo.jobIdx = i - nPlanes;
                qNodeInfo.premium = job.Praemie - CalculateFlightCostNoTank(job.VonCity, job.NachCity, plane->ptVerbrauch, plane->ptGeschwindigkeit);
                qNodeInfo.duration = kDurationExtra + Cities.CalcFlugdauer(job.VonCity, job.NachCity, plane->ptGeschwindigkeit);
                qNodeInfo.earliest = job.Date;
                qNodeInfo.latest = job.BisDate;
            }
        }

        /* edges */
        for (int i = 0; i < g.nNodes; i++) {
            auto &qNodeInfo = g.nodeInfo[i];
            std::vector<std::pair<int, int>> neighborList;
            neighborList.reserve(g.nNodes);
            for (int j = nPlanes; j < g.nNodes; j++) {
                if (i == j) {
                    continue; /* self edge not allowed */
                }

                int startCity = (i >= nPlanes) ? mJobList[i - nPlanes].auftrag.NachCity : mPlaneStates[i].startCity;
                int destCity = mJobList[j - nPlanes].auftrag.VonCity;
                startCity = Cities.find(startCity);
                destCity = Cities.find(destCity);
                assert(startCity >= 0 && startCity < Cities.AnzEntries());
                assert(destCity >= 0 && destCity < Cities.AnzEntries());
                if (startCity != destCity) {
                    g.adjMatrix[i][j].cost = CalculateFlightCostNoTank(startCity, destCity, plane->ptVerbrauch, plane->ptGeschwindigkeit);
                    g.adjMatrix[i][j].cost -= getPremiumEmptyFlight(plane, startCity, destCity);
                    g.adjMatrix[i][j].duration = kDurationExtra + Cities.CalcFlugdauer(startCity, destCity, plane->ptGeschwindigkeit);
                } else {
                    g.adjMatrix[i][j].cost = 0;
                    g.adjMatrix[i][j].duration = 0;
                }

                /* we skip some edges for the 'best' edges */
                if (g.nodeInfo[j].premium <= 0) {
                    continue; /* job has no premium (after deducting flight cost) */
                }
                if (g.nodeInfo[i].earliest > g.nodeInfo[j].latest) {
                    continue; /* not possible because date constraints */
                }
                neighborList.emplace_back(j, g.nodeInfo[j].premium - g.adjMatrix[i][j].cost);
            }

            std::sort(neighborList.begin(), neighborList.end(), [](const std::pair<int, int> &a, const std::pair<int, int> &b) { return a.second > b.second; });
            for (const auto &n : neighborList) {
                qNodeInfo.bestNeighbors.push_back(n.first);
            }
        }
#ifdef PRINT_DETAIL
        printGraph(mPlaneStates, mJobList, graphs[pt]);
#endif
    }
    return graphs;
}

bool BotPlaner::applySolutionForPlane(int planeId, const BotPlaner::Solution &solution) {
    assert(planeId >= 0x1000000 && qPlanes.IsInAlbum(planeId));

    for (auto &iter : solution.jobs) {
        if (iter.jobIdx < 0 || iter.jobIdx >= mJobList.size()) {
            redprintf("BotPlaner::applySolutionForPlane(): Skipping invalid job!");
            continue;
        }
        auto &job = mJobList[iter.jobIdx];
        const auto &startTime = iter.start;
        const auto &endTime = iter.end;

        /* take jobs that have not been taken yet */
        if (!job.wasTaken()) {
            int outAuftragsId = -1;
            switch (job.owner) {
            case JobOwner::TravelAgency:
                GameMechanic::takeFlightJob(qPlayer, job.id, outAuftragsId);
                break;
            case JobOwner::LastMinute:
                GameMechanic::takeLastMinuteJob(qPlayer, job.id, outAuftragsId);
                break;
            case JobOwner::Freight:
                GameMechanic::takeFreightJob(qPlayer, job.id, outAuftragsId);
                break;
            case JobOwner::International:
                assert(job.sourceId != -1);
                GameMechanic::takeInternationalFlightJob(qPlayer, job.sourceId, job.id, outAuftragsId);
                break;
            case JobOwner::InternationalFreight:
                assert(job.sourceId != -1);
                GameMechanic::takeInternationalFreightJob(qPlayer, job.sourceId, job.id, outAuftragsId);
                break;
            default:
                redprintf("BotPlaner::applySolutionForPlane(): Unknown job source: %ld", job.owner);
                return false;
            }

            if (outAuftragsId < 0) {
                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic returned error when trying to take job!");
                return false;
            }
            job.id = outAuftragsId;
            if (job.isFreight()) {
                job.owner = JobOwner::BacklogFreight;
            } else {
                job.owner = JobOwner::Backlog;
            }
        }

        /* plan taken jobs */
        if (job.isFreight()) {
            if (!GameMechanic::planFreightJob(qPlayer, planeId, job.id, startTime.getDate(), startTime.getHour())) {
                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic::planFreightJob returned error!");
                redprintf("Tried to schedule %s at %s %ld", Helper::getJobName(job.auftrag).c_str(), Helper::getWeekday(startTime.getDate()).c_str(),
                          startTime.getHour());
                return false;
            }
        } else {
            if (!GameMechanic::planFlightJob(qPlayer, planeId, job.id, startTime.getDate(), startTime.getHour())) {
                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic::planFlightJob returned error!");
                redprintf("Tried to schedule %s at %s %ld", Helper::getJobName(job.auftrag).c_str(), Helper::getWeekday(startTime.getDate()).c_str(),
                          startTime.getHour());
                return false;
            }
        }

        /* check flight time */
        bool found = false;
        const auto &qFlightPlan = qPlanes[planeId].Flugplan.Flug;
        for (SLONG d = 0; d < qFlightPlan.AnzEntries(); d++) {
            const auto &flug = qFlightPlan[d];
            if (flug.ObjectType != 2) {
                continue;
            }
            if (flug.ObjectId != job.id) {
                continue;
            }

            found = true;

            if (PlaneTime(flug.Startdate, flug.Startzeit) != startTime) {
                redprintf("BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: GameMechanic scheduled job (%s) at different start time (%s %d "
                          "instead of "
                          "%s %d)!",
                          (LPCTSTR)qPlanes[planeId].Name, d, Helper::getJobName(job.auftrag).c_str(), (LPCTSTR)Helper::getWeekday(flug.Startdate),
                          flug.Startzeit, (LPCTSTR)Helper::getWeekday(startTime.getDate()), startTime.getHour());
            }
            if ((PlaneTime(flug.Landedate, flug.Landezeit) + kDurationExtra) != endTime) {
                redprintf(
                    "BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: GameMechanic scheduled job (%s) with different landing time (%s %d "
                    "instead of %s %d)!",
                    (LPCTSTR)qPlanes[planeId].Name, d, Helper::getJobName(job.auftrag).c_str(), (LPCTSTR)Helper::getWeekday(flug.Landedate), flug.Landezeit,
                    (LPCTSTR)Helper::getWeekday(endTime.getDate()), endTime.getHour());
            }
        }
        if (!found) {
            redprintf("BotPlaner::applySolutionForPlane(): Did not find job %s in flight plan!", Helper::getJobName(job.auftrag).c_str());
        }
    }
    return true;
}

int BotPlaner::planFlights(const std::vector<int> &planeIdsInput, bool bUseImprovedAlgo) {
#ifdef PRINT_OVERALL
    auto t_begin = std::chrono::steady_clock::now();
#endif
#ifdef PRINT_DETAIL
    hprintf("BotPlaner::planFlights(): Current time: %d", Sim.GetHour());
#endif

    mScheduleFromTime = {Sim.Date, Sim.GetHour() + kAvailTimeExtra};

    /* find valid plane IDs */
    std::vector<int> planeIds;
    for (auto i : planeIdsInput) {
        if (qPlanes.IsInAlbum(i) != 0) {
            planeIds.push_back(i);
        }
    }

    /* prepare list of jobs */
    collectAllFlightJobs(planeIds);

    /* statistics of existing jobs */
    int nPreviouslyOwned = 0;
    int nNewJobs = 0;
    for (const auto &job : mJobList) {
        if (job.wasTaken()) {
            nPreviouslyOwned++;
        } else {
            nNewJobs++;
        }
    }

    /* prepare list of planes */
    mPlaneStates.clear();
    mPlaneStates.reserve(planeIds.size());
    for (auto i : planeIds) {
        assert(i >= 0x1000000 && qPlanes.IsInAlbum(i));

        mPlaneStates.push_back({});
        auto &planeState = mPlaneStates.back();
        planeState.planeId = i;
        planeState.bJobIdAssigned.resize(mJobList.size());

        /* determine when and where the plane will be available */
        std::tie(planeState.availTime, planeState.startCity) = Helper::getPlaneAvailableTimeLoc(qPlanes[i], mScheduleFromTime);
        planeState.startCity = Cities.find(planeState.startCity);
        assert(planeState.startCity >= 0 && planeState.startCity < Cities.AnzEntries());
#ifdef PRINT_DETAIL
        Helper::checkPlaneSchedule(qPlayer, i, false);
        hprintf("BotPlaner::planFlights(): After %s %ld: Plane %s is in %s @ %s %d", (LPCTSTR)Helper::getWeekday(mScheduleFromTime.getDate()),
                mScheduleFromTime.getHour(), (LPCTSTR)qPlanes[i].Name, (LPCTSTR)Cities[planeState.startCity].Kuerzel,
                (LPCTSTR)Helper::getWeekday(planeState.availTime.getDate()), planeState.availTime.getHour());
#endif
    }

    /* find number of unique plane types */
    findPlaneTypes();

    /* prepare graph */
    mGraphs = prepareGraph();

    /* start algo */
    int nJobsScheduled{0};
    int totalGain{0};
    if (bUseImprovedAlgo) {
        std::tie(nJobsScheduled, totalGain) = algo2();
    } else {
        std::tie(nJobsScheduled, totalGain) = algo1();
    }

    /* check statistics */
    int nPreviouslyOwnedScheduled = 0;
    int nNewJobsScheduled = 0;
    for (const auto &job : mJobList) {
        if (job.assignedtoPlaneIdx < 0) {
            continue;
        }
        if (job.wasTaken()) {
            nPreviouslyOwnedScheduled++;
        } else {
            nNewJobsScheduled++;
        }
    }

#ifdef PRINT_OVERALL
    hprintf("Scheduled %d out of %d existing jobs.", nPreviouslyOwnedScheduled, nPreviouslyOwned);
    hprintf("Scheduled %d out of %d new jobs.", nNewJobsScheduled, nNewJobs);
#endif

#ifdef PRINT_OVERALL
    auto t_end = std::chrono::steady_clock::now();
    auto delta = std::chrono::duration_cast<std::chrono::milliseconds>(t_end - t_begin).count();
    if (bUseImprovedAlgo) {
        std::cout << "Elapsed time in total using algo2(): " << delta << " ms" << std::endl;
    } else {
        std::cout << "Elapsed time using total in algo1(): " << delta << " ms" << std::endl;
    }
#endif

    return totalGain;
}

bool BotPlaner::applySolution() {
    /* apply solution */
    int totalGain = 0;
    int totalDiff = 0;
    for (int p = 0; p < mPlaneStates.size(); p++) {
        int planeId = mPlaneStates[p].planeId;

        /* kill existing flight plans */
        SLONG oldGain = Helper::calculateScheduleGain(qPlayer, planeId);
        GameMechanic::killFlightPlanFrom(qPlayer, planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());

        auto &bestSolution = mPlaneStates[p].currentSolution;
        applySolutionForPlane(planeId, bestSolution);

        SLONG newGain = Helper::calculateScheduleGain(qPlayer, planeId);
        SLONG diff = newGain - oldGain;
        totalGain += newGain;
        totalDiff += diff;

#ifdef PRINT_DETAIL
        Helper::checkPlaneSchedule(qPlayer, p, false);
        if (diff > 0) {
            hprintf("%s: Improved gain: %d => %d (+%d)", (LPCTSTR)qPlanes[planeId].Name, oldGain, newGain, diff);
        } else {
            hprintf("%s: Gain did not improve: %d => %d (%d)", (LPCTSTR)qPlanes[planeId].Name, oldGain, newGain, diff);
        }
#endif
    }

#ifdef PRINT_OVERALL
    if (totalDiff > 0) {
        hprintf("Total gain improved: %d (+%d)", totalGain, totalDiff);
    } else {
        hprintf("Total gain did not improve: %d (%d)", totalGain, totalDiff);
    }
#endif

    return true;
}


#ifndef BOT_PLANER_H_
#define BOT_PLANER_H_

#include "compat.h"

#include <cassert>
#include <climits>
#include <deque>
#include <random>
#include <string>
#include <unordered_map>
#include <vector>

extern const int kAvailTimeExtra;
extern const int kDurationExtra;
extern const int kScheduleForNextDays;

extern int kNumToAdd;
extern int kNumToRemove;
extern int kTempStart;
extern int kTempStep;

class PlaneTime {
  public:
    PlaneTime() = default;
    PlaneTime(int date, int time) : mDate(date), mTime(time) { normalize(); }

    int getDate() const { return mDate; }
    int getHour() const { return mTime; }

    PlaneTime &operator+=(int delta) {
        mTime += delta;
        normalize();
        return *this;
    }

    PlaneTime &operator-=(int delta) {
        mTime -= delta;
        normalize();
        return *this;
    }
    PlaneTime operator+(int delta) const {
        PlaneTime t = *this;
        t += delta;
        return t;
    }
    PlaneTime operator-(int delta) const {
        PlaneTime t = *this;
        t -= delta;
        return t;
    }
    bool operator==(const PlaneTime &other) const { return (mDate == other.mDate && mTime == other.mTime); }
    bool operator!=(const PlaneTime &other) const { return (mDate != other.mDate || mTime != other.mTime); }
    bool operator>(const PlaneTime &other) const {
        if (mDate == other.mDate) {
            return (mTime > other.mTime);
        }
        return (mDate > other.mDate);
    }
    bool operator>=(const PlaneTime &other) const {
        if (mDate == other.mDate) {
            return (mTime >= other.mTime);
        }
        return (mDate > other.mDate);
    }
    bool operator<(const PlaneTime &other) const { return other > *this; }
    bool operator<=(const PlaneTime &other) const { return other >= *this; }
    void setDate(int date) {
        mDate = date;
        mTime = 0;
    }

  private:
    void normalize() {
        while (mTime >= 24) {
            mTime -= 24;
            mDate++;
        }
        while (mTime < 0) {
            mTime += 24;
            mDate--;
        }
    }
    int mDate{0};
    int mTime{0};
};

class Graph {
  public:
    struct Node {
        int jobIdx{-1};
        int premium{0};
        int duration{0};
        int earliest{0};
        int latest{INT_MAX};
        std::vector<int> bestNeighbors;
    };

    struct Edge {
        int cost{-1};
        int duration{-1};
    };

    struct NodeState {
        /* both algos: */
        PlaneTime startTime{};
        int cameFrom{-1};
        /* algo 1 only: */
        PlaneTime availTime{};
        bool visitedThisTour{false};
        int numVisited{0};
        int outIdx{0};
        /* algo 2 only: */
        int nextNode{-1};
    };

    Graph(int numPlanes, int numJobs) : nPlanes(numPlanes), nNodes(numPlanes + numJobs), nodeInfo(nNodes), adjMatrix(nNodes), nodeState(nNodes) {
        for (int i = 0; i < nNodes; i++) {
            adjMatrix[i].resize(nNodes);
        }
    }

    void resetNodes() {
        for (int i = 0; i < nNodes; i++) {
            nodeState[i] = {};
        }
    }

    int nPlanes;
    int nNodes;
    std::vector<Node> nodeInfo;
    std::vector<std::vector<Edge>> adjMatrix;
    std::vector<NodeState> nodeState;
};

class BotPlaner {
  public:
    enum class JobOwner { Planned, PlannedFreight, Backlog, BacklogFreight, TravelAgency, LastMinute, Freight, International, InternationalFreight };
    struct JobScheduled {
        JobScheduled(int idx, PlaneTime a, PlaneTime b) : jobIdx(idx), start(a), end(b) {}
        int jobIdx{};
        PlaneTime start;
        PlaneTime end;
    };
    struct Solution {
        Solution() = default;
        Solution(int p) : totalPremium(p) {}
        std::deque<JobScheduled> jobs;
        int totalPremium{0};
    };
    struct PlaneState {
        /* static data */
        int planeId{-1};
        int planeTypeId{-1};
        int startCity{-1};
        /* both algos: */
        PlaneTime availTime{};
        Solution currentSolution{0};
        /* algo 1 only: */
        std::vector<int> bJobIdAssigned;
        /* algo 2 only: */
        PlaneTime currentTime{};
        int currentNode{-1};
        int numNodes{0};
        int currentPremium{0};
        int currentCost{0};
    };

    BotPlaner() = default;
    BotPlaner(PLAYER &player, const CPlanes &planes, JobOwner jobOwner, std::vector<int> intJobSource);

    int planFlights(const std::vector<int> &planeIdsInput, bool bUseImprovedAlgo);
    bool applySolution();

  private:
    struct FlightJob {
        FlightJob(int i, int j, CAuftrag a, JobOwner o) : id(i), sourceId(j), auftrag(a), owner(o) { assert(i >= 0x1000000); }
        bool wasTaken() const {
            return owner == JobOwner::Planned || owner == JobOwner::PlannedFreight || owner == JobOwner::Backlog || owner == JobOwner::BacklogFreight;
        }
        bool isFreight() const {
            return owner == JobOwner::PlannedFreight || owner == JobOwner::Freight || owner == JobOwner::InternationalFreight ||
                   owner == JobOwner::BacklogFreight;
        }

        int id{};
        int sourceId{-1};
        CAuftrag auftrag;
        JobOwner owner;
        /* both algos: */
        int assignedtoPlaneIdx{-1};
    };

    struct JobSource {
        JobSource(CAuftraege *ptr, JobOwner o) : jobs(ptr), owner(o) {}
        JobSource(CFrachten *ptr, JobOwner o) : freight(ptr), owner(o) {}
        CAuftraege *jobs{nullptr};
        CFrachten *freight{nullptr};
        int sourceId{-1};
        JobOwner owner{JobOwner::Backlog};
    };

    void printGraph(const std::vector<PlaneState> &planeStates, const std::vector<FlightJob> &list, const Graph &g);

    /* preparation */
    void findPlaneTypes();
    void collectAllFlightJobs(const std::vector<int> &planeIds);
    std::vector<Graph> prepareGraph();

    /* algo 1 */
    Solution algo1FindFlightPlan(Graph &g, int planeIdx, PlaneTime availTime, const std::vector<int> &eligibleJobIds);
    std::pair<int, int> algo1();

    /* algo 2 */
    inline int allPlaneGain() {
        int iterGain = 0;
        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            iterGain += mPlaneStates[planeIdx].currentPremium - mPlaneStates[planeIdx].currentCost;
        }
        return iterGain;
    }
    void savePath(int planeIdx, std::vector<int> &path) const;
    void restorePath(int planeIdx, const std::vector<int> &path);
    void killPath(int planeIdx);
    void printNodeInfo(const Graph &g, int nodeIdx) const;
    bool algo2ShiftLeft(Graph &g, int nodeToShift, int shiftT, bool commit);
    bool algo2ShiftRight(Graph &g, int nodeToShift, int shiftT, bool commit);
    bool algo2MakeRoom(Graph &g, int nodeToMoveLeft, int nodeToMoveRight);
    void algo2GenSolutionsFromGraph(int planeIdx);
    void algo2ApplySolutionToGraph();
    int algo2FindNext(const Graph &g, PlaneState &planeState, int choice) const;
    void algo2InsertNode(Graph &g, int planeIdx, int nextNode);
    void algo2RemoveNode(Graph &g, int planeIdx, int currentNode);
    int algo2RunForPlaneRemove(int planeIdx, int temperature, int numToRemove);
    int algo2RunForPlaneAdd(int planeIdx, int temperature, int numToAdd, int choice);
    std::pair<int, int> algo2();

    /* apply solution */
    bool applySolutionForPlane(int planeId, const BotPlaner::Solution &solution);

    /* randomness */
    inline int getRandInt(int min, int max) {
        std::uniform_int_distribution<int> dist(min, max);
        return dist(mMT);
    }

    PLAYER &qPlayer;
    JobOwner mJobOwner;
    std::vector<int> mIntJobSource;
    const CPlanes &qPlanes;
    PlaneTime mScheduleFromTime;

    /* state */
    std::vector<const CPlane *> mPlaneTypeToPlane;
    std::vector<FlightJob> mJobList;
    std::unordered_map<int, int> mExistingJobsById;
    std::vector<PlaneState> mPlaneStates;
    std::vector<Graph> mGraphs;

    /* randomness source */
    std::random_device mRD;
    std::mt19937 mMT{mRD()};
};

#endif // BOT_PLANER_H_



#include "BotHelper.h"
#include "BotPlaner.h"
#include "compat_global.h"
#include "compat_misc.h"
#include "GameMechanic.h"

#include <iostream>

int64_t run(bool useImproved, int numPasses);

int64_t run(bool useImproved, int numPasses) {
    Init();

    auto &qPlayer = Sim.Players.Players[0];

    std::vector<int> planeIds;
    for (int i = 0; i < 10; i++) {
        planeIds.push_back(qPlayer.BuyPlane(106, nullptr));
        planeIds.push_back(qPlayer.BuyPlane(111, nullptr));
        planeIds.push_back(qPlayer.BuyPlane(111, nullptr));
    }

    for (auto &plane : qPlayer.Planes) {
        plane.Flugplan.StartCity = plane.Ort = Sim.HomeAirportId;
        plane.Flugplan.UpdateNextFlight();
        plane.Flugplan.UpdateNextStart();
        plane.CheckFlugplaene(qPlayer.PlayerNum);
    }

    for (int i = 0; i < numPasses; i++) {
        // hprintf("******************** planning pass %d ********************", i);
        auto source = BotPlaner::JobOwner::International;
        std::vector<int> cities;
        if (source == BotPlaner::JobOwner::TravelAgency) {
            ReisebueroAuftraege.FillForReisebuero();
        } else if (source == BotPlaner::JobOwner::International) {
            for (int cityNum = 0; cityNum < AuslandsAuftraege.size(); cityNum++) {
                GameMechanic::refillFlightJobs(cityNum);
                cities.push_back(cityNum);
            }
        }

        BotPlaner planer(qPlayer, qPlayer.Planes, source, cities);
        planer.planFlights(planeIds, useImproved);
        planer.applySolution();
        int nIncorrect = Helper::checkFlightJobs(qPlayer, true);
        if (nIncorrect > 0) {
            break;
        }
    }

    int64_t totalGain = 0;
    for (auto planeId : planeIds) {
        totalGain += Helper::calculateScheduleGain(qPlayer, planeId);
    }
    std::cout << "total gain this run: " << Insert1000erDots(totalGain).c_str() << std::endl;
    return totalGain;
}

static const int numAveraged = 5;

int64_t benchmark(bool useImproved, int numPasses);

int64_t benchmark(bool useImproved, int numPasses)
{
    std::cout << "kNumToRemove = " << kNumToRemove << std::endl;
    std::cout << "kTempStart = " << kTempStart << std::endl;
    std::cout << "kTempStep = " << kTempStep << std::endl;

    std::vector<int64_t> r;
    for (int i = 0; i < numAveraged; i++) {
        r.push_back(run(useImproved, numPasses));
    }
    int64_t mean = std::accumulate(r.begin(), r.end(), 0) / numAveraged;
    int64_t stddev = std::accumulate(r.begin(), r.end(), 0LL, [mean](int64_t acc, int64_t val) {
        return acc + (val - mean)*(val - mean);
    });
    stddev = std::round(std::sqrt(stddev / numAveraged));
    
    std::cout << "averaged benchmark result: " << Insert1000erDots(mean).c_str() << " (stddev = " << Insert1000erDots(stddev).c_str() << ")" << std::endl;
    return mean;
}

int main(int argc, char *argv[]) {

    bool useImproved = false;
    if (argc > 1) {
        useImproved = atoi(argv[1]) > 0;
    }
    int numPasses = 1;
    if (argc > 2) {
        numPasses = atoi(argv[2]);
    }
    if (argc > 3) {
        kNumToRemove = atoi(argv[3]);
    }
    if (argc > 4) {
        kTempStart = atoi(argv[4]);
    }
    if (argc > 5) {
        kTempStep = atoi(argv[5]);
    }

    benchmark(useImproved, numPasses);

    redprintf("END");

    return 0;
}

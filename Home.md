#include <algorithm>
#include <cassert>
#include <chrono>
#include <climits>
#include <deque>
#include <iostream>
#include <unordered_map>
#include <vector>

// Game interface

class Plane {
  public:
    int mSeats{300};
    int mSpeed{1000};
    int mRange{10000};
    int mFuelCostPerKM{1};
    int mType{0};
};

class FlightJob {
  public:
    int mPassengers{300};
    int mStartCity{0};
    int mDestCity{0};

    int mPremium{50000};
    int mFine{100000};

    int mEarliest{0};
    int mLatest{6};
};

int CalcDistance(int startCity, int destCity) { return 5000 * std::abs(startCity - destCity); }

int CalcDuration(const Plane &plane, int startCity, int destCity) {
    int dist = CalcDistance(startCity, destCity);
    return (dist + plane.mSpeed - 1) / plane.mSpeed;
}

int CalcCost(const Plane &plane, int startCity, int destCity) { return plane.mFuelCostPerKM * CalcDistance(startCity, destCity); }

void printJob(const FlightJob &job) {
    std::cout << job.mStartCity << " => " << job.mDestCity;
    std::cout << " (" << job.mPassengers << ", " << CalcDistance(job.mStartCity, job.mDestCity);
    std::cout << ", P: " << job.mPremium << " $, F: " << job.mFine << " $)";
    std::cout << std::endl;
}

// Test set

std::vector<FlightJob> createTestJobs(int count) {
    std::vector<FlightJob> list(count);
    for(int i = 0; i < list.size(); i++) {
        list[i].mStartCity = (i % 4);
        list[i].mDestCity = (list[i].mStartCity + 1 + (i%3)) % 4;
        list[i].mPremium *= (1 + i%3);
        if(i%2 == 0) {
            list[i].mEarliest = i%7;
            list[i].mLatest = i%7;
        }
    }
    return list;
}

// Algo data types

class PlaneTime {
  public:
    PlaneTime() = default;
    PlaneTime(int date, int time) : mDate(date), mTime(time) {}

    int getDate() const { return mDate; }
    int getHour() const { return mTime; }

    PlaneTime &operator+=(int delta) {
        mTime += delta;
        while (mTime >= 24) {
            mTime -= 24;
            mDate++;
        }
        return *this;
    }

    PlaneTime &operator-=(int delta) {
        mTime -= delta;
        while (mTime < 0) {
            mTime += 24;
            mDate--;
        }
        return *this;
    }
    PlaneTime operator+(int delta) {
        PlaneTime t = *this;
        t += delta;
        return t;
    }
    PlaneTime operator-(int delta) {
        PlaneTime t = *this;
        t -= delta;
        return t;
    }
    void setDate(int date) {
        mDate = date;
        mTime = 0;
    }

  private:
    int mDate{0};
    int mTime{0};
};

struct Node {
    int premium{0};
    int duration{0};
    int earliest{0};
    int latest{0};
};

struct Edge {
    int cost{0};
    int duration{0};
};

struct NodeState {
    bool visited{false};
    PlaneTime availTime{};
    PlaneTime startTime{};
    int outIdx{0};
    int cameFrom{-1};
};

class Graph {
  public:
    Graph(int numNodes, int numNodeTypes) : nNodes(numNodes),  nNodesTypes(numNodeTypes), nodeInfo(numNodeTypes), adjMatrix(numNodeTypes), nodeState(numNodes) {
        for (int p = 0; p < numNodeTypes; p++) {
            nodeInfo[p].resize(numNodes);
            adjMatrix[p].resize(numNodes);
            for (int i = 0; i < numNodes; i++) {
                adjMatrix[p][i].resize(numNodes);
            }
        }
    }

    void resetNodes(int planeId) {
        for(int i = 0; i < nNodes; i++) {
            nodeState[i] = {};
            nodeState[i].outIdx = planeId + 1;
        }
    }

    int nNodes;
    int nNodesTypes;
    std::vector< std::vector<Node> > nodeInfo;
    std::vector< std::vector< std::vector<Edge> > > adjMatrix;
    std::vector<NodeState> nodeState;
};

struct Solution {
    std::deque<std::pair<int, PlaneTime>> jobs;
    int totalPremium{INT_MIN};
};

struct PlaneState {
    PlaneTime availTime{};
    int availCity{};
    std::vector<int> eligibleJobIds;
    std::vector<int> assignedJobIds;
    Solution currentSolution{};
};

struct JobState {
    int jobID{};
    int numEligiblePlanes{0};
    int assignedtoPlaneId{-1};
};

void printSolution(const Solution &solution, const std::vector<FlightJob> &list) {
    std::cout << "Found solution with premium = " << solution.totalPremium << std::endl;
    for (const auto &i : solution.jobs) {
        std::cout << i.second.getDate() << ":" << i.second.getHour() << "  ";
        const auto &job = list[i.first - 1];
        printJob(job);
    }
    std::cout << std::endl;
}

void printGraph(std::vector<FlightJob>& list, const Graph& g, int p) {
    int nNodes = g.nodeInfo.size();
    std::cout << "digraph G {" << std::endl;
    for (int i = 0; i < nNodes; i++) {
        auto &curInfo = g.nodeInfo[p][i];
        auto &curState = g.nodeState[i];

        std::cout << "node" << i << " [";
        if (i > 0) {
            auto &job = list[i - 1];
            std::cout << "label=\"" << job.mStartCity << " => " << job.mDestCity << "\\n";
            // std::cout << "(" << job.mPassengers  << ", " << CalcDistance(job.mStartCity, job.mDestCity);
            // std::cout << ", P: " << job.mPremium << " $, F: " << job.mFine << " $)\\n";
            std::cout << "earning " << curInfo.premium << " $, " << curInfo.duration << " hours\\n";
            std::cout << "earliest: " << curInfo.earliest << ", latest " << curInfo.latest << "\"";
        } else {
            std::cout << "label=\"start\",shape=Mdiamond";
        }
        std::cout << "];" << std::endl;
    }
    for (int i = 0; i < nNodes; i++) {
        for (int j = 0; j < nNodes; j++) {
            std::cout << "node" << i << " -> "
                      << "node" << j << " [";
            std::cout << "label=\"" << g.adjMatrix[p][i][j].cost << " $, " << g.adjMatrix[p][i][j].duration << " h\"";
            std::cout << "];" << std::endl;
        }
    }
    std::cout << "}" << std::endl;
}

Solution findFlightPlan(Graph& g, int p, int availCity, PlaneTime availTime) {
    auto t_begin = std::chrono::steady_clock::now();

    /* simple backtracing algo */
    int nVisited = 0;
    PlaneTime currentTime{availTime};
    int currentPremium = 0;
    int currentCost = 0;
    int currentNode = 0;
    g.resetNodes(p);

    std::vector<Solution> solutions;
    int bestPremium = 0;
    int bestPremiumIdx = -1;
    while (currentNode >= 0) {
        const auto &curInfo = g.nodeInfo[p][currentNode];
        auto &curState = g.nodeState[currentNode];
        if (curState.visited == 0) {
            curState.visited = 1;
            nVisited++;

            currentPremium += curInfo.premium;

            curState.availTime = currentTime;
            if (currentTime.getDate() < curInfo.earliest) {
                currentTime.setDate(curInfo.earliest);
            }
            curState.startTime = currentTime;

            currentTime += curInfo.duration;
        }

        /*std::cout << "Now examining node " << currentNode << ", visited "<< nVisited << std::endl;
        std::cout << "currentPremium: " << currentPremium << std::endl;
        std::cout << "currentCost: " << currentCost << std::endl;
        std::cout << "currentTime: " << currentTime.getDate() << ":" << currentTime.getHour() << std::endl;
        std::cout << std::endl;*/

        /* found solution? */
        if (nVisited == g.nNodes) {
            Solution solution;
            solution.totalPremium = currentPremium - currentCost;
            int n = currentNode;
            while (n > 0) {
                solution.jobs.emplace_front(n, g.nodeState[n].startTime);
                n = g.nodeState[n].cameFrom;
            }
            solutions.emplace_back(std::move(solution));

            if (solutions.back().totalPremium > bestPremium) {
                bestPremium = solutions.back().totalPremium;
                bestPremiumIdx = solutions.size() - 1;
            }

            // printSolution(solutions.back(), list);
        }

        /* determine next node */
        while (curState.outIdx < g.nNodes) {
            if (curState.outIdx == currentNode || g.nodeState[curState.outIdx].visited) {
                curState.outIdx++;
                continue;
            }
            auto arrivalTime = currentTime + g.adjMatrix[p][currentNode][curState.outIdx].duration;
            if (arrivalTime.getDate() > g.nodeInfo[p][curState.outIdx].latest) {
                curState.outIdx++;
                continue;
            }
            break;
        }

        if (curState.outIdx < g.nNodes) {
            /* advance to next node */
            int nextNode = curState.outIdx++;
            currentCost += g.adjMatrix[p][currentNode][nextNode].cost;
            currentTime += g.adjMatrix[p][currentNode][nextNode].duration;

            g.nodeState[nextNode].cameFrom = currentNode;

            currentNode = nextNode;
        } else {
            /* no nodes left to visit, back-track */

            if (currentNode == 0) {
                /* we are back at the start, we are done here */
                break;
            }
            int prevNode = curState.cameFrom;

            assert(curState.visited == 1);
            curState.visited = 0;
            nVisited--;
            currentPremium -= curInfo.premium;
            currentTime = curState.availTime;

            currentCost -= g.adjMatrix[p][prevNode][currentNode].cost;
            currentTime -= g.adjMatrix[p][prevNode][currentNode].duration;

            curState.outIdx = p + 1;

            currentNode = prevNode;
        }
    }

    if (bestPremiumIdx == -1) {
        std::cout << "Could not find any solution!" << std::endl;
        return {};
    }
    
    auto t_end = std::chrono::steady_clock::now();
    auto delta = std::chrono::duration_cast<std::chrono::microseconds>(t_end - t_begin).count();
    std::cout << "Elapsed time: " << delta << " microseconds" << std::endl;

    return solutions[bestPremiumIdx];
}

int main() {
    auto jobList = createTestJobs(10);
    std::vector<JobState> jobState(jobList.size());
    std::sort(jobList.begin(), jobList.end(), [](const FlightJob& a, const FlightJob& b){ return a.mPremium > b.mPremium; });
    for(int i = 0; i < jobList.size(); i++) {
        jobState[i].jobID = i;

        printJob(jobList[i]);
    }

    std::vector<Plane> planes(2);
    std::vector<PlaneState> planeStates(2);

    planes[1].mRange *= 2;
    planes[1].mType++;
    int nPlanes = planes.size();

    /* find number of unique plane types */
    int nPlaneTypes = 0;
    std::vector<int> planeIdToType(nPlanes);
    std::vector<Plane> planeTypeToPlane;
    {
        std::unordered_map<int, int> mapOldType2NewType;
        for(int i = 0; i < nPlanes; i++) {
            if(planes[i].mType == -1) {
                planeIdToType[i] = nPlaneTypes++;
                planeTypeToPlane.push_back(planes[i]);
                continue;
            }
            if(mapOldType2NewType.end() == mapOldType2NewType.find(planes[i].mType)) {
                mapOldType2NewType[planes[i].mType] = nPlaneTypes++;
                planeTypeToPlane.push_back(planes[i]);
            }
            planeIdToType[i] = mapOldType2NewType[planes[i].mType];
        }
        assert(planeIdToType.size() == nPlanes);
        assert(planeTypeToPlane.size() == nPlaneTypes);
        std::cout << "There are " << nPlanes << " planes of " << nPlaneTypes << " types";
    }

    /* prepare job list */
    for(int i = 0; i < nPlanes; i++) {
        /* filter jobs that exceed range / seats */
        for (int j = 0; j < jobList.size(); j++) {
            auto &job = jobList[j];
            if (job.mPassengers <= planes[i].mSeats && CalcDistance(job.mStartCity, job.mDestCity) <= planes[i].mRange) {
                planeStates[i].eligibleJobIds.push_back(j);
                jobState[j].numEligiblePlanes++;
            }
        }
        std::cout << "Plane " << i << " is able to fly " << planeStates[i].eligibleJobIds.size() << " / " << jobList.size() << " jobs" << std::endl;
    }

    /* prepare graph */
    int nNodes = jobList.size() + 1;
    Graph g(nNodes, nPlaneTypes);
    for(int p = 0; p < nPlaneTypes; p++) {
        int planeType = planeIdToType[p];
        for (int i = 0; i < nNodes; i++) {
            if (i >= nPlanes) {
                auto &job = jobList[i - nPlanes];
                g.nodeInfo[p][i].premium = job.mPremium - CalcCost(planeTypeToPlane[planeType], job.mStartCity, job.mDestCity);
                g.nodeInfo[p][i].duration = CalcDuration(planeTypeToPlane[planeType], job.mStartCity, job.mDestCity);
                g.nodeInfo[p][i].earliest = job.mEarliest;
                g.nodeInfo[p][i].latest = job.mLatest;
            } else {
                g.nodeInfo[p][i].earliest = 0;
                g.nodeInfo[p][i].latest = INT_MAX;
            }

            for (int j = 0; j < nNodes; j++) {
                int startCity = (i >= nPlanes) ? jobList[i - nPlanes].mDestCity : planeStates[i].availCity;
                int destCity = (j >= nPlanes) ? jobList[j - nPlanes].mStartCity : planeStates[j].availCity;
                if (startCity != destCity) {
                    g.adjMatrix[p][i][j].cost = CalcCost(planeTypeToPlane[planeType], startCity, destCity);
                    g.adjMatrix[p][i][j].duration = CalcDuration(planeTypeToPlane[planeType], startCity, destCity);
                } else {
                    g.adjMatrix[p][i][j].cost = 0;
                    g.adjMatrix[p][i][j].duration = 0;
                }
            }
        }
    }

    for(int p = 0; p < nPlanes; p++) {
        auto& state = planeStates[p];
        auto newSolution = findFlightPlan(g, p, state.availCity, state.availTime);
        if(newSolution.totalPremium > state.currentSolution.totalPremium) {
            state.currentSolution = newSolution;

            std::cout << "New best solution is: " << std::endl;
            printSolution(newSolution, jobList);
            printGraph(jobList, g, p);
        }
    }
    return 0;
}

#include <cassert>
#include <deque>
#include <iostream>
#include <vector>

// Game interface

class Plane {
public:
    int mSeats{300};
    int mSpeed{1000};
    int mRange{10000};
    int mFuelCostPerKM{1};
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

int CalcDistance(int startCity, int destCity) {
    return 10000 * std::abs(startCity - destCity);
}

int CalcDuration(const Plane &plane, int startCity, int destCity) {
    int dist = CalcDistance(startCity, destCity);
    return (dist + plane.mSpeed - 1) / plane.mSpeed;
}

int CalcCost(const Plane &plane, int startCity, int destCity) {
    return plane.mFuelCostPerKM * CalcDistance(startCity, destCity);
}

void printJob(const FlightJob& job) {
    std::cout << job.mStartCity << " => " << job.mDestCity;
    std::cout << " (" << job.mPassengers  << ", " << CalcDistance(job.mStartCity, job.mDestCity);
    std::cout << ", P: " << job.mPremium << " $, F: " << job.mFine << " $)";
    std::cout << std::endl;
}

// Test set

std::vector<FlightJob> createTestJobs() {
    std::vector<FlightJob> list(3);
    list[0].mDestCity = list[1].mStartCity = 1;
    list[1].mDestCity = list[2].mStartCity = 2;
    list[2].mDestCity = 3;

    list[0].mEarliest = list[0].mLatest = 3;
    list[2].mEarliest = list[2].mLatest = 3;
    return list;
}

// Algo data types

class Time {
public:
    int getDate() const { return mDate; }
    int getTime() const { return mTime; }
    Time operator+=(int delta) {
        mTime += delta;
        while(mTime >= 24) {
            mTime -= 24;
            mDate++;
        }
        return *this;
    }
    Time operator+(int delta) {
        Time t = *this;
        t += delta;
        return t;
    }
    Time operator-=(int delta) {
        mTime -= delta;
        while(mTime < 0) {
            mTime += 24;
            mDate--;
        }
        return *this;
    }
    Time operator-(int delta) {
        Time t = *this;
        t -= delta;
        return t;
    }
    int setDate(int date) { mDate = date; mTime = 0; }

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
    int visited{0};
    Time availTime{};
    Time startTime{};
    int outIdx{0};
    int cameFrom{-1};
};

struct Solution {
    std::deque<std::pair<int, Time>> jobs;
    int totalPremium;
};

void printSolution(const Solution& solution, const std::vector<FlightJob>& list) {
    std::cout << "Found solution with premium = " << solution.totalPremium << std::endl;
    for(const auto& i : solution.jobs) {
        std::cout << i.second.getDate() << ":" << i.second.getTime() << "  ";
        const auto& job = list[i.first - 1];
        printJob(job);
    }
    std::cout << std::endl;
}

void printGraph(std::vector<FlightJob> list, const std::vector<Node>& nodeInfo, const std::vector<NodeState>& nodeState, const std::vector< std::vector<Edge> >& edges)
{
    int nNodes = nodeInfo.size();
    std::cout << "digraph G {" << std::endl;
    for(int i = 0; i < nNodes; i++) {
        auto& curInfo = nodeInfo[i];
        auto& curState = nodeState[i];

        std::cout << "node" << i << " [";
        if(i > 0) {
            auto& job = list[i - 1];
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
    for(int i = 0; i < nNodes; i++) {
        for(int j = 0; j < nNodes; j++) {
            std::cout << "node" << i << " -> " << "node" << j << " [";
            std::cout << "label=\"" << edges[i][j].cost << " $, " << edges[i][j].duration << " h\"";
            std::cout << "];" << std::endl;
        }
    }
    std::cout << "}" << std::endl;
}

void findFlightPlan(Plane &plane, std::vector<FlightJob>& inputList, int availCity, Time availTime) {
    /* filter jobs that exceed range / seats */
    std::vector<FlightJob> list;
    for(const auto &i : inputList) {
        if(i.mPassengers <= plane.mSeats && CalcDistance(i.mStartCity, i.mDestCity) <= plane.mRange) {
            list.push_back(i);
            printJob(i);
        }
    }

    /* prepare graph */
    int nNodes = list.size() + 1;
    std::vector<Node> nodeInfo(nNodes);
    std::vector< std::vector<Edge> > adjMatrix(nNodes);
    for(int i = 0; i < nNodes; i++) {
        if(i > 0) {
            nodeInfo[i].premium = list[i - 1].mPremium - CalcCost(plane, list[i - 1].mStartCity, list[i - 1].mDestCity);
            nodeInfo[i].duration = CalcDuration(plane, list[i - 1].mStartCity, list[i - 1].mDestCity);
            nodeInfo[i].earliest = list[i - 1].mEarliest;
            nodeInfo[i].latest = list[i - 1].mLatest;
        } else {
            nodeInfo[i].earliest = 0;
            nodeInfo[i].latest = INT_MAX;
        }

        adjMatrix[i].resize(nNodes);
        for(int j = 0; j < nNodes; j++) {
            int startCity = (i == 0) ? availCity : list[i - 1].mDestCity;
            int destCity = (j == 0) ? availCity : list[j - 1].mStartCity;
            adjMatrix[i][j].cost = CalcCost(plane, startCity, destCity);
            adjMatrix[i][j].duration = CalcDuration(plane, startCity, destCity);
        }
    }

    std::vector<NodeState> nodeState(nNodes);
    int nVisited = 0;
    Time currentTime = availTime;
    int currentPremium = 0;
    int currentCost = 0;
    int currentNode = 0;

    std::vector<Solution> solutions;
    int bestPremium = 0;
    int bestPremiumIdx = -1;
    while(currentNode >= 0) {
        auto& curInfo = nodeInfo[currentNode];
        auto& curState = nodeState[currentNode];
        if(curState.visited == 0) {
            curState.visited = 1;
            nVisited++;

            currentPremium += curInfo.premium;

            curState.availTime = currentTime;
            if(currentTime.getDate() < curInfo.earliest) {
                currentTime.setDate(curInfo.earliest);
            }
            curState.startTime = currentTime;

            currentTime += curInfo.duration;
        }

        /*std::cout << "Now examining node " << currentNode << ", visited "<< nVisited << std::endl;
        std::cout << "currentPremium: " << currentPremium << std::endl;
        std::cout << "currentCost: " << currentCost << std::endl;
        std::cout << "currentTime: " << currentTime.getDate() << ":" << currentTime.getTime() << std::endl;
        std::cout << std::endl;*/

        /* found solution? */
        if(nVisited == nNodes) {
            Solution solution;
            solution.totalPremium = currentPremium - currentCost;
            int n = currentNode;
            while (n > 0) {
                solution.jobs.emplace_front(n, nodeState[n].startTime);
                n = nodeState[n].cameFrom;
            }
            solutions.emplace_back(std::move(solution));

            if(solutions.back().totalPremium > bestPremium) {
                bestPremium = solutions.back().totalPremium;
                bestPremiumIdx = solutions.size() - 1;
            }

            printSolution(solutions.back(), list);
        }

        /* determine next node */
        while(curState.outIdx < nNodes) {
            if(curState.outIdx == currentNode || nodeState[curState.outIdx].visited) {
                curState.outIdx++;
                continue;
            }
            auto arrivalTime = currentTime + adjMatrix[currentNode][curState.outIdx].duration;
            if(arrivalTime.getDate() > nodeInfo[curState.outIdx].latest) {
                curState.outIdx++;
                continue;
            }
            break;
        }

        if(curState.outIdx < nNodes) {
            /* advance to next node */
            int nextNode = curState.outIdx++;
            currentCost += adjMatrix[currentNode][nextNode].cost;
            currentTime += adjMatrix[currentNode][nextNode].duration;

            nodeState[nextNode].cameFrom = currentNode;

            currentNode = nextNode;
        } else {
            /* back track */
            if(currentNode == 0) {
                break;
            }
            int prevNode = curState.cameFrom;

            assert(curState.visited == 1);
            curState.visited = 0;
            nVisited--;
            currentPremium -= curInfo.premium;
            currentTime = curState.availTime;

            currentCost -= adjMatrix[prevNode][currentNode].cost;
            currentTime -= adjMatrix[prevNode][currentNode].duration;

            curState.outIdx = 0;

            currentNode = prevNode;
        }
    }

    std::cout << "Best solution is:" << std::endl;
    if(bestPremiumIdx != -1) {
        printSolution(solutions[bestPremiumIdx], list);
    }

    printGraph(list, nodeInfo, nodeState, adjMatrix);
}

int main() {
    auto list = createTestJobs();
    Plane plane;
    Time time;
    findFlightPlan(plane, list, 0, time);
}
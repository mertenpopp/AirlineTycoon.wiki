
bool BotPlaner::algo2SwapNodes(Graph &g, int planeIdx, int currentNode) {
    auto &qPlaneState = mPlaneStates[planeIdx];
    int nextNode = g.nodeState[currentNode].nextNode;
    int prevNode = g.nodeState[currentNode].cameFrom;
    if(nextNode == -1 || prevNode == -1) {
        return false;
    }
    int overnextNode = g.nodeState[nextNode].nextNode;

    /* go back to prev node */
    auto currentTime = g.nodeState[prevNode].startTime;
    currentTime += g.nodeInfo[prevNode].duration;
    assert(g.adjMatrix[currentNode][nextNode].duration >= 0);

    /* cost/gain of nodes stays the same, but edges change */
    auto currentCost = qPlaneState.currentCost;
    assert(g.adjMatrix[prevNode][currentNode].duration >= 0);
    assert(g.adjMatrix[currentNode][nextNode].duration >= 0);
    currentCost -= g.adjMatrix[prevNode][currentNode].cost;
    currentCost -= g.adjMatrix[currentNode][nextNode].cost;
    if (overnextNode != -1) {
        currentCost -= g.adjMatrix[nextNode][overnextNode].cost;
    }

    /* go to "next node" first, ... */
    if (g.adjMatrix[prevNode][nextNode].duration < 0) {
        return false;
    }
    currentCost += g.adjMatrix[prevNode][nextNode].cost;
    currentTime += g.adjMatrix[prevNode][nextNode].duration;

    if (currentTime.getDate() < g.nodeInfo[nextNode].earliest) {
        currentTime.setDate(g.nodeInfo[nextNode].earliest);
    }

    if(currentTime.getDate() > g.nodeInfo[nextNode].latest) {
        return false;
    }
    assert(currentTime.getDate() <= g.nodeInfo[nextNode].latest);


    auto startTimeNextNode = qPlaneState.currentTime;
    qPlaneState.currentTime += g.nodeInfo[nextNode].duration;

    /* ... then go to "current node" ... */
    if (g.adjMatrix[nextNode][currentNode].duration < 0) {
        return false;
    }
    currentCost += g.adjMatrix[nextNode][currentNode].cost;
    currentTime += g.adjMatrix[nextNode][currentNode].duration;

    if (currentTime.getDate() < g.nodeInfo[currentNode].earliest) {
        currentTime.setDate(g.nodeInfo[currentNode].earliest);
    }
    if (currentTime.getDate() > g.nodeInfo[currentNode].latest) {
        return false;
    }
    auto startTimeCurrentNode = qPlaneState.currentTime;
    currentTime += g.nodeInfo[currentNode].duration;

    /* check if we still reach overnext in time */
    if (overnextNode != -1) {
        if (g.adjMatrix[currentNode][overnextNode].duration < 0) {
            return false;
        }
        currentCost += g.adjMatrix[currentNode][overnextNode].cost;
        int duration = g.adjMatrix[currentNode][overnextNode].duration;
        currentTime += duration;
        /* the swap shall not shift overnext node by even one hour, otherwise,
         * we have to check the entire schedule again */
        if (duration < 0 || currentTime > g.nodeState[overnextNode].startTime) {
            return false;
        }
    }

    /* swap possible, commit */
    linkNodes(g, prevNode, nextNode);
    linkNodes(g, nextNode, currentNode);
    linkNodes(g, currentNode, overnextNode);
    g.nodeState[currentNode].startTime = startTimeCurrentNode;
    g.nodeState[nextNode].startTime = startTimeNextNode;
    qPlaneState.currentCost = currentCost;
    qPlaneState.currentTime = currentTime;
    return true;
}

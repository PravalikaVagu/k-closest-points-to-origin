# k-closest-points-to-origin
# leetcode 973 solution
class Solution(object):
    def kClosest(self, points, k):
        distance = []
        for p in points:
            if len(distance) <= k-1:
                heapq.heappush(distance,(-p[0]**2-p[1]**2,p))
            else:
                if -p[0]**2-p[1]**2 > distance[0][0]:
                    heapq.heappop(distance)
                    heapq.heappush(distance,(-p[0]**2-p[1]**2,p))
        res = []
        for i in range (k):
            res.append(heapq.heappop(distance)[1])
        return res

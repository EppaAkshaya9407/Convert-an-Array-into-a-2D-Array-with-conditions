# Convert-an-Array-into-a-2D-Array-with-conditions
class Solution:
    def findMatrix(self, nums: list[int]) -> list[list[int]]:
        count=Counter(nums)
        r=[]
        m=max(count.values())
        for k in range(m):
            r1=[]
            for i,c in count.items():
                if c>=1:
                   r1.append(i)
                   count[i]-=1
            r.append(r1)
        return r



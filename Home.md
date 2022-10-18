规划求解：从列表中选取任意个元素凑出一个特定整数。[参考](https://blog.51cto.com/u_12126819/4902806)

```python
def find_sum(num_list, expect):
    # 缩小数组范围，将比设定值大的元素抛弃
    nums = []
    for i in num_list:
        if i < expect_data:
            nums.append(i)

    nums.sort(reverse=True)
    for i in range(0, 2 ** len(nums)):
        # 将循环的值转变为参数列表
        nums_coefficient = str(bin(i))[2:].rjust(len(nums), '0')
        # 将参数列表和原数组进行乘积运算得到新的列表
        combine_list = list(map(lambda x: x[0] * int(x[1]), zip(l, nums_coefficient)))
        # 对列表进行求和取值
        sumdata = sum(combine_list)
        if abs(sumdata - expect) < 10:
            print(list(filter(lambda x: x > 0, combine_list)))
            break

num_list = [136,1,145,78,60,75,521,445,619,274,412,225,385,559,115,6]
find_sum(num_list, 1685)
```
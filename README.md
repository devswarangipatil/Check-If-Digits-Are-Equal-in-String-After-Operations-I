# Check-If-Digits-Are-Equal-in-String-After-Operations-I

You are given a string s consisting of digits. Perform the following operation repeatedly until the string has exactly two digits:

For each pair of consecutive digits in s, starting from the first digit, calculate a new digit as the sum of the two digits modulo 10.
Replace s with the sequence of newly calculated digits, maintaining the order in which they are computed.
Return true if the final two digits in s are the same; otherwise, return false.

 class Solution:
 
    def hasSameDigits(self, s: str) -> bool:
        digits = [int(digit) for digit in s]  # converting to int array for easy manipulation
        while len(digits) > 2:
            newS = []  # this variable will hold the resulting array after this step
            for pos in range(0,len(digits)-1):
                # iterating through the current digits for pairwise sum
                pairSum = digits[pos] + (digits[pos+1] if pos+1 < len(s) else 0)
                newS.append(pairSum % 10)  # adding digit to result
            digits = newS


        return digits[0] == digits[1]

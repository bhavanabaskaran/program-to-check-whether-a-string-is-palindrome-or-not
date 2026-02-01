# program-to-check-whether-a-string-is-palindrome-or-not
def rev(inputString):
return inputString[::-1]
def isPalindrome(inputString):
reverseString = rev(inputString)
if (inputString == reverseString):
return True
return False
s = input(&quot;Enter a string: &quot;)
result = isPalindrome(s)
if result == 1:
print(&quot;The string is palindrome&quot;)
else:
print(&quot;The string is not palindrome&quot;)

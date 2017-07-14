```
# Comments begin with hash

stdout puts "Hello, world!"

stdout puts 2 squared

1 + 2 + 3 + 4
1 + (2 + (3 + 4))
# NO OPERATOR PRECEDANCE, right-to-left
1 + 2 * 3 + 4
1 + (2 * (3 + 4))

# paragraphs
[ 1 2 3 4 5 ]
  map fn |x| x * x
  reduce fn |m v| m + v
# vs
([ 1 2 3 4 5 ] map (fn |x| x * x)) reduce (fn |m v| m + v)

# fibonacci
def fib |n: 0..1| n
def fib |n: Integer|
  ((n - 1) fib) + ((n - 2) fib)

# if
if x > 0
  x + 1
else
  x + 2

if x > 0
  x + 1
else if x < 0
  x + 2

unless x > 0
  x + 1
else unless x < 0
  x + 2

if x > 0 then x + 1
if x > 0 then x + 1 else x + 2

# while
while x < 5
  x += 1
until x < 5
  x += 1

while x < 5 do x += 1

# do-while
do
  x += 1
while x < 5
do
  x += 1
until x < 5

do x += 1 while x < 5
```
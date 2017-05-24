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
```
```
def print($msg):
    say $msg

def saySomething($func,$msg):
    $func($msg)
    print(Hi)
    say Heyo

saySomething(print,Hello)

# Compile into:
say Hello
say Hi
say Heyo
```
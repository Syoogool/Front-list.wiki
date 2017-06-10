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

##  每个单词的首字母大写  其他小写
```javascript 
function titleCase(str) {
  var arr = str.split(' ');
  var newStr = '';
  for (var i = 0; i < arr.length; i++) {
    var strUpper = arr[i].slice(0,1).toUpperCase();
    var strLower = arr[i].slice(1).toLowerCase();
    if (i < arr.length-1) {
      newStr += strUpper + strLower + " ";
    } else {
      newStr += strUpper + strLower;
    }
    
  }
  return newStr;
}

titleCase("I'm a little tea pot");
```

##  求多组数组中的最大值
```javascript
function largestOfFour(arr) {
  var newArr = [];
  for (var i = 0; i < arr.length; i++) {
    newArr.push( Math.max.apply(Math,arr[i]) );
  }
  return Math.max.apply(Math,newArr);
}

largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);
```
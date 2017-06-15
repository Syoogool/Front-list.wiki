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

## 检测某个单词是否以某个substr结尾
```javascript
function confirmEnding(str, target) {
  // "Never give up and good luck will find you."
  // -- Falcor
  var strLen = str.length,
      targetLen = target.length;
  if (str.slice(strLen - targetLen) === target ) {
    return true;
  } else {
    return false;
  }
  
}

confirmEnding("Bastian", "n");
```

## 重复多遍输出一个单词

```javascript
function repeatStringNumTimes(str, num) {
  // repeat after me
  var newArr ='';
  for (var i = 0; i < num; i++) {
    newArr += str;
  }
  return newArr;
}

repeatStringNumTimes("abc", 3);
```

## 把数组拆分成多个数组
```javascript
function chunkArrayInGroups(arr, size) {
  // Break it up.
  var result = [],
      len = Math.ceil(arr.length / size);
     for (var i = 0; i < len; i++) {
       result.push(arr.slice(size * i, size * (i + 1) ));
     }
  return result;
}

chunkArrayInGroups(["a", "b", "c", "d"], 2);
```


## 判断一个字符串中的字母是否都在另外一个字符串中（不管大小写）

```javascript
function mutation(arr) {
  //  格式化字符串大小写
  var str = arr[0].toLowerCase(),
      substr = arr[1].toLowerCase();
     var result = true;
      console.log(str,substr);
  for (var i = 0; i < substr.length; i++) {
    // 每次循环判断结果的叠加： 有假则假，全部为真才真
    result = str.indexOf(substr.charAt(i)) !== -1 && result;

  }
  return result;
}

mutation(["hello", "hey"]);
```

## 过滤数组中的"假值"元素 ("",0,false,NaN,undefined,null)

```javascript
function bouncer(arr) {
  // 注意： 特别是NaN最好利用与自身不相等的特性判断
  
  var checkArr = ["", false, null, 0, undefined];
  var newArr= [];
  arr.filter(function(item, index, arr) {
     if( checkArr.indexOf(item) === -1 && (item === item) ) {
       newArr.push(item);
     }
  });
  return newArr;
}

bouncer([7, "ate", "", false, NaN, 9]);
```

## 向数组插入一个值  返回其所处区间段（需要排序数组）

> 这个题给我的感受就是思路重要  明白了其实就是找出插入的这个值在有序数组中的索引号就简单了

```javascript
function getIndexToIns(arr, num) {
  // Find my place in this sorted array.
     arr.push(num);
     var sortFuc = function(a,b) {return a - b ;};
  console.log(arr);
      
  return arr.sort(sortFuc).indexOf(num);
}

getIndexToIns([3, 10, 5], 3);    //  should return 0
getIndexToIns([2, 5, 10], 15);   //  should return 3.
```

## 返回两个数组中非共同拥有的元素 

```javascript
function diffArray(arr1, arr2) {
  var newArr = [];
  // arr1元素若不在arr2中，添加到新数组，同理arr2 返回新数组.
  arr1.filter(function(item, index, arr1) {
    if ( arr2.indexOf(item) === -1) {
      newArr.push(item);
    }
  });
  arr2.filter(function(item, index, arr2) {
    if ( arr1.indexOf(item) === -1) {
      newArr.push(item);
    }
  });
  
  return newArr;
}

diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]);

```

## 找出数组中重复的元素

```javascript
function duplicates(arr) {
    function sort(a,b) {
        return a - b;
    }
   var newArr = arr.sort(sort),
       result = [];
    // 思路通过map  比较有序数组的前后两项是否相等  如果相等 把没在result数组中的加入数组
    newArr.map(function(item, index, arr) {
        if (item === arr[index +1]) {
             if ( result.indexOf(item) === -1) {
                 result.push(item);
             }
        }
    });
    return result;
    
}

duplicates([1, 2, 4, 4, 3, 3, 1, 5, 3]).sort()
```
> 还有一个思路是不用排序的： 用filter 刷选出 item 的index  不等于自身的index的元素   并且加入之前没有加入过的新数组


## 不定参数函数个参数之和
```javascript
function useArguments() {
  return Array.prototype.slice.call(arguments).reduce(function(prev, cur, index, arr) {
      return prev + cur;
  })
}
```


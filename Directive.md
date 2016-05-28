## Directive 

module 
### 종류 
E : element 요소, module name으로 바로 사용 가능 e.g <kr-switcher> </kr-switcher>
A : attribute e.g <div switcher>
C : class e.g <div class="switcher">
M : comment 주석. 잘 사용하지 않음 e.g  

angular.module("kr-switcher",[]).directive("switcher",[function(){}]));

1. js import
2. app에 외부 모듈 추가 
  var app = angular.module("filterApp", ['kr-input']);
3. directive에 restric에 선언되어 있는것 확인한 후 그에 맞게 적용 
<input type="text" placeholder="이름검색" ng-model="q" kr-input/>
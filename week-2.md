* todo 

- 생성자 함수 
객체의 속성이름을 똑같게 하려면 = '틀'을 만들어 놓으려면 = '오타'로 인한 오류를 줄이려면
생성자 함수를 이용.
            //'대문자'로 만드는 것이 특징.
            //틀을 만들어 놨기 때문에, 속성에 오타날 일이 없음. 
            function Todo(title, end){
                this.title = title;
                this.end = end;
            }
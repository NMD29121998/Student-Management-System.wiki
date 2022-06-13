# 학생관리

1. 설계 및 개발의 내용
> 
먼저 사용하기 쉽도록 모든 파일이 포함된 폴더를 만들어야 한다.
각 페이지에는 3개의 파일이 필요하다. (js,css,html)
사용 중일 때 이미지를 저장하기 위해 1개의 폴더를 사용한다. 폴더를 추가하여 비디오 및 오디오를 추가할 수도 있다.
파일마다 기능이 다르다.
> 
* HTML(HyperText Markup Language) : 웹 페이지, 즉 World Wide Web에 표시되는 정보 조각을 만들기 위해 설계된 마크업 언어이다.
* CSS(Cascading Style Sheets) : HTML 문서가 표시되는 방식을 정의합니다. CSS는 특히 웹 디자인에 유용합니다. 이를 통해 디자이너는 웹 사이트의 모든 페이지에 디자인된 스타일을 쉽고 빠르게 동시에 적용할 수 있다.
* JavaScript는 HTML과 WEB의 프로그래밍 언어이다. 가볍고 클라이언트 측 스크립트가 사용자와 상호 작용하고 동적 웹 페이지를 생성할 수 있도록 구현하는 웹 페이지의 일부로 가장 일반적으로 사용된다. 객체 지향 기능을 갖춘 해석된 프로그램 언어이다.


2. 기능 설계
* 관리자의 추가 정보에서 저장소에 대한 사용자 데이터를 입력하는 테이블을 만든다.
>    
전체 이름 값은 2 자가 되어야 한다 .전화 번호는 전체 9 자이어야하며 숫자로 작성해야한다.올바른 가밀 형식을 사용하려면 Gmail 주소를 사용해야 한다.
> 
    if (_.isEmpty(fullname)) {
        fullname = '';
        document.getElementById('fullname-error').innerHTML = '입력하시오';

    } else if (fullname.length <= 2) {
        fullname = '';
        document.getElementById('fullname-error').innerHTML = '이름은 2자 이상이어야 합니다.';

    } else if (fullname.length > 15) {
        fullname = '';
        document.getElementById('fullname-error').innerHTML = '이름은 15자 이상 안됩니다.';
    } else {
        document.getElementById('fullname-error').innerHTML = '';

    }
    if (_.isEmpty(gmail)) {
        gmail = '';
        document.getElementById('gmail-error').innerHTML = '이메일 입력하시오';

    } else if (!gmailisvalid(gmail)) {
        gmail = '';
        document.getElementById('gmail-error').innerHTML = '이메일 아닙니다.다시입력히시오.';
    } else {
        document.getElementById('gmail-error').innerHTML = '';
    }
    if (_.isEmpty(phone)) {
        phone = '';
        document.getElementById('phone-error').innerHTML = '전화번호 입력하시오';
    } else if (phone.length <= 10) {
        phone = '';
        document.getElementById('phone-error').innerHTML = '전화번호 아닙니다.다시입력히시오.';
    } else {
        document.getElementById('phone-error').innerHTML = '';

    }

> 함수가 있는 성별은 성별을 선택하기 위해 둘 중 하나를 선택하는 라디오 형식을 사용한다.설정된 조건을 충족하는 전체 정보를 입력한 후 데이터는 푸시에 남아 있다.

* 데이터베이스의 데이터를 가져 와서 테이블로 표시한다.
> 먼저 데이터베이스에 입력된 각 값으로 테이블을 만든다.
> 정보를 테이블에 전달하려면id와 함께 내부에 데이터 값을 넣어야 한다.
* 테이블에 대한 삭제 기능 생성
> 먼저 삭제할 값을 결정해야 한다. id로 삭제할 위치를 찾는다. 아이디=인덱스.삭제할 값 확인 후splice를 이용하여 삭제
* 보안 기능
> 관리자 정보는 학생 정보와 동일하게 입력한다. 그러나 관리자 정보는 다른 데이터베이스에 저장된 비밀번호와 전화번호가 필요하다.
데이터베이스에 저장된 전화번호와 비밀번호로 로그인 정보를 얻어 입력 값과 비교 입력 값이 데이터 값과 일치하면 학생관리 페이지로 이동한다. 비밀번호 또는 전화번호가 데이터베이스에 없는 경우, 웹사이트는 계정 및 비밀번호를 확인하는 메시지를 재전송한다.

* 검색 기능
>  검색 상자에서 값을 가져온다. on keyup 기능을 사용하여 데이터 입력 시 키보드의 
버튼누름 이벤트를 포착한다.테이블의 각 행 값을 필터링(Filtering)한다. 중복 값이 ​​있는 행이 표시되다.

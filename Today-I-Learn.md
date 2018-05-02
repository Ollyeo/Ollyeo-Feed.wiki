# Today I Learn

## Ant Design 

### Form

* Ant 디자인에서 Form 만들기는 조금 까다롭다.

* Form.create({onFieldsChange, mapPropsToFields, onValueChange}).(ReactComponent)

** onFieldsChange : 특정 Component가 변경되었을 때 실행, changedFields라는 arguments로 대상을 알려줌.
** mapPropsToFields : Props를 Fields로 변경하게 해주는 함수 onFieldsChange실행 이후에 실행된다.
return 값을 object로 하며 각 필드값을 Form.createFormField라는 함수를 통해 정의 해줘야하며 값을 변경할 경우 { value: 변경할 값 }의형식으로 변경해주면 된다.

### Do File
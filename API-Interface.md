## Headers

|Key|Value|
|----|----|
|Content-Type|application/json|

## Host + base path

https://t291f98bt1.execute-api.ap-northeast-1.amazonaws.com/api

## Endpoints

|Method|Path|URL parameters|Body(example)| Response Body(example) |
|----|----|----|----|----|
|POST|/accounts| | { fb_account_name: '12341234' }| { auth_code: 'abcd1234' }|
|POST|/accounts/validate| | { fb_account_name: '12341234', auth_code: 'abcd1234' }| { status: 'authorized' }|

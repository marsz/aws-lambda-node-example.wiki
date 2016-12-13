## Headers

|Key|Value|
|----|----|
|Content-Type|application/json|

## Host + base path

https://t291f98bt1.execute-api.ap-northeast-1.amazonaws.com/api

## Endpoints

|Method|Path|URL parameters|Body(example)| Response Body(example) |
|----|----|----|----|----|
|POST|/accounts| | { account_name: 'aloha' }| { account_name: 'aloha', auth_code: 'abcd1234' }|
|POST|/accounts/validate| | { auth_code: 'abcd1234' }| { account_name: 'aloha', status: 'authorized' }|

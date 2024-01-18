서버 리스트 구성 시 해당 리스트 내에 서버를 추가하는 함수들의 차이에 대한 정리입니다.

크게 3가지(memcached_server_list_append, server_add, memcached_server_push)로 분류됩니다.

세 가지에 대한 간단한 차이표는 아래와 같습니다.
|                                  	|  server_add  	| memcached_server_list_append 	| memcached_server_push 	|
|----------------------------------	|:------------:	|:----------------------------:	|:---------------------:	|
|              전역성              	|       X      	|               O              	|           O           	|
|       추가 가능한 서버 개수      	|       1      	|               1              	|           n           	|
|             리턴 타입            	| error number 	|          server list         	|      error number     	|
| Distribution Hash<br>재생성 여부 	|       O      	|               X              	|           O           	|
|  Ketama.weighted<br>플래그 설정  	|       O      	|               X              	|           O           	|

## server_add
- hosts.cc 모듈에서만 접근가능한 지역 함수입니다.
- 하나의 서버를 서버 리스트에 추가합니다.
- 성공적으로 추가 시 MEMCACHED_SUCCESS를 실패 시 에러를 반환합니다.

## memcached_server_list_append
- 사용자가 접근이 가능한 전역 함수입니다.
- 하나의 서버를 서버 리스트에 추가합니다.
- 성공적으로 추가 시 해당 서버 리스트의 주소값을 실패 시 NULL을 반환합니다.

## memcached_server_push
- 사용자가 접근이 가능한 전역 함수입니다.
- 서버 리스트를 인자로 주어 다수 개의 서버를 추가할 수 있습니다.
- 성공적으로 추가 시 MEMCACHED_SUCCESS를 실패 시 에러를 반환합니다.

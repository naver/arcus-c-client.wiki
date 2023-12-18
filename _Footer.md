## 참조

### 1) arcus c client init
- do_arcus_init 함수 일부 코드
  - 사용자가 서버 모델 초기화 메소드로 `arcus_connect` 함수 호출 시 실행되는 함수입니다.
```c
static inline arcus_return_t do_arcus_init(memcached_st *mc, ...)
  /* code */
  memcached_behavior_set(mc, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, 1);
  memcached_behavior_set(mc, MEMCACHED_BEHAVIOR_DISTRIBUTION,    MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY);
  memcached_behavior_set_key_hash(mc, MEMCACHED_HASH_MD5);
```

### 2) 서버 노드 포인터
- consistent hash ring을 구성하는 요소들을 의미합니다.
- 서버 노드 인덱스와 고유 문자열(ip, port, index)를 해싱한 값(hash key)을 저장합니다.
- libmemcached 에서 이를 가리키는 말로 '포인터' 라는 용어를 사용하고 있습니다.


### 3) 구성에 필요한 문자열이 40개인 이유
- ketama weight가 true인 경우, 무조건 md5 hash를 활용하게 됩니다.
- md5 해싱 결과는 128 bit 이고, consistent hash ring 구성을 위한 hash key는 32bit이므로 하나의 해시값로부터 4개의 포인터를 얻을 수 있습니다.
- 클러스터 내 weight가 모두 동일하면, 하나의 서버 노드는 160개의 포인터를 가지므로 40개의 문자열만 만들면 됩니다.

### 4) consistent hash ring 구성을 위한 정렬 중 동일 해시값 존재 시
- 해당 hash key를 만든 두 서버의 hostname, port를 strcmp 함수를 활용하여 비교합니다.

### 5) 기본 포인터 개수
- 클러스터 내 weight가 모두 동일하거나 weight가 설정되지 않아 서버마다의 포인터 수가 동일한 경우를 의미합니다. 
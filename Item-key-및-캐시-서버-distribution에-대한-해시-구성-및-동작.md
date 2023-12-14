## Item key 관련 hash function(base_hash) 지정
- base_hash(기본 hash function)를 설정하며, 이후 Item key를 해당 function을 통해 해싱합니다. 
- default
  - libmemcached : `one at a time(Jenkins hash)`
  - arcus : `md5`[1](arcus-c-client-init-코드-일부-(do_arcus_init)) 
- 관련 함수

  ```c
  memcached_return_t memcached_behavior_set_key_hash(memcached_st *ptr, memcached_hash_t type)
  ```
  - type 인자를 통해 주어진 Item key에 대해 hash function을 지정

    ```c
      MEMCACHED_HASH_DEFAULT, //one at a time (Jenkins hash)
      MEMCACHED_HASH_MD5,
      MEMCACHED_HASH_CRC,
      MEMCACHED_HASH_FNV1_64,
      MEMCACHED_HASH_FNV1A_64,
      MEMCACHED_HASH_FNV1_32,
      MEMCACHED_HASH_FNV1A_32,
      MEMCACHED_HASH_HSIEH,
      MEMCACHED_HASH_MURMUR,
      MEMCACHED_HASH_JENKINS, //lookup3 (Jenkins hash)
      MEMCACHED_HASH_CUSTOM,
      MEMCACHED_HASH_MAX, //it is used for error
    ```
- 단일 서버를 활용할 경우 해싱 알고리즘에 관계없이 해싱을 하지않고, 0을 반환합니다.
- key 해싱 시마다 특별히 해싱 알고리즘을 지정하지 않으면, 설정된 base_hash(기본 hash function)를 활용하게 됩니다.

## 캐시 서버 distribution 관련 hash function(distribution_hash) 지정
- default
  - libmemcached : `one at a time(Jenkins hash)`
  - arcus : `md5`
- 현재 distribution 구성에서 실제로 해당 해시 함수를 활용하고 있지 않습니다.
- 관련 함수

  ```c
  memcached_return_t memcached_behavior_set_distribution_hash(memcached_st *ptr, memcached_hash_t type)
  ```
## distribution type
- item key에 대한 서버 클러스터 내에 distribution 방식에 대한 설정입니다.
- default
  - libmemcached : `MEMCACHED_DISTRIBUTION_MODULA`
  - arcus : `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY`
- `KETAMA_SPY`는 `KETAMA`와 동작은 같으나 서버 해시 키 구성이 java client 와 동일
- 전체 type은 아래와 같습니다.

  ```c
    MEMCACHED_DISTRIBUTION_MODULA,
    MEMCACHED_DISTRIBUTION_CONSISTENT,
    MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA,
    MEMCACHED_DISTRIBUTION_RANDOM,
    MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY,
    MEMCACHED_DISTRIBUTION_CONSISTENT_WEIGHTED,
    MEMCACHED_DISTRIBUTION_VIRTUAL_BUCKET,
    MEMCACHED_DISTRIBUTION_CONSISTENT_MAX
  ```
- 전체 type 중 continuum hash ring을 구성하는 type은 아래와 같습니다.
  - MEMCACHED_DISTRIBUTION_CONSISTENT
  - MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA
  - MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY
  - MEMCACHED_DISTRIBUTION_CONSISTENT_WEIGHTED

## ketama weight
- 초기 default 값
  - libmemcached : `false`
  - arcus : `true`
- weight의 설정에 따라 continuum hash ring 구성 방식이 달라집니다.
  - weight == true
    - 기본 서버 노드 포인터 개수 : 160개
    - 서버마다 서로 다른 포인터 개수 지정 가능
    - hash 알고리즘 : md5
  - wehgit == false
    - 기본 서버 노드 포인터 개수 : 100개 
    - 서버마다 서로 다른 포인터 개수 지정 불가
    - hash 알고리즘 : base_hash (지정된 알고리즘)
- weight 설정 시, 자동으로 distribution type이 변경되는 문제가 있습니다.
  - 해당 로직에서 다음과 같은 주석이 있으며, 최신 버전의 libmemcached에서도 수정되지 않고 있습니다.

    ```
     /**
       @note We try to keep the same distribution going. This should be deprecated and rewritten.
     */
    ```


## 참조
### arcus c client init 코드 일부 (do_arcus_init)
```c
  memcached_behavior_set(mc, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, 1);
  memcached_behavior_set(mc, MEMCACHED_BEHAVIOR_DISTRIBUTION,    MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY);
  memcached_behavior_set_key_hash(mc, MEMCACHED_HASH_MD5);
```
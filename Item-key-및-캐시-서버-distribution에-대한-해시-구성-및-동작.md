C Client에서 서버 클러스터 환경 내 Item key 분배 방식에 대한 내용입니다.

libmemcached에서는 10가지의 해시 알고리즘을 내장하고 있으며, Item key에 대한 해시(base_hash)와 서버 distribution을 위한 해시(distribution_hash)를 따로 지정할 수 있습니다.
  - [Item key 관련 hash function(base_hash) 지정](#Item-key-관련-hash-functionbase_hash-지정)
  - [캐시 서버 distribution 관련 hash function(distribution_hash) 지정](#캐시-서버-distribution-관련-hash-functiondistribution_hash-지정)

distribution 방식의 경우 7가지의 distribution 방식을 지정 가능하며, 그 중 4가지 방식이 continuum hash ring을 구성하게 됩니다.
  - [distribution type](#distribution-type)

continuum hash ring 구성 시 weight를 줌으로써 생성되는 서버마다의 노드 포인터 수를 다르게 지정할 수 있습니다.
  - [ketama weight](#ketama-weight)


## Item key 관련 hash function(base_hash) 지정
- base_hash(기본 hash function)를 설정하며, 이후 Item key를 해당 function을 통해 해싱합니다. 
- default
  - libmemcached : `one at a time`
  - arcus : `md5` [<sup>참조</sup>](#arcus-c-client-init)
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
- 일반적으로 `memcached_behavior_set_key_hash` 함수를 활용하나 아래의 함수를 통해 Item key 마다 직접 해싱 알고리즘을 선택할 수도 있습니다.
  ```c
  uint32_t libhashkit_digest(const char *key, size_t key_length, hashkit_hash_algorithm_t hash_algorithm)
  {
    switch (hash_algorithm)
    {
    /* do hash algorithm */
    }
  }
  ```
  - 해당 함수와 관련된 내용의 글을 보면 다음과 같습니다.
    ```
    This method is provided for
    the convenience of higher\-level language bindings and is not necessary
    for normal memcache operations.
    ```
  - C가 아닌 다른 고급 프로그래밍 언어와의 binding을 위한 용도로 보이며, 현재 사용하고 있지 않는 기능입니다.

## 캐시 서버 distribution 관련 hash function(distribution_hash) 지정
- 서버 클러스터 내에 서버 id에 대한 distribution_hash 를 설정합니다
- 하지만 현재 distribution 구성에서 실제로 해당 해시 함수를 활용하고 있지는 않습니다.
- default
  - libmemcached : `one at a time(Jenkins hash)`
  - arcus : `md5`
- 관련 함수

  ```c
  memcached_return_t memcached_behavior_set_distribution_hash(memcached_st *ptr, memcached_hash_t type)
  ```
## distribution type
- item key에 대한 서버 클러스터 내에 distribution 방식에 대한 설정입니다.
- default
  - libmemcached : `MEMCACHED_DISTRIBUTION_MODULA`
  - arcus : `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY`

- 관련 함수
  - `memcached_behavior_set` 함수를 활용하여 설정이 가능합니다.

    ```c
    memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_DISTRIBUTION, type)
    ```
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
    - 해당 방식의 distribution 동작 방식은 KETAMA와 동일합니다.
  - MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA
    - 해싱에 사용되는 서버 노드 포인터 키 구성이 다음과 같습니다.
      - 서버가 default port(11211)을 사용하는 경우 : `[hostname]-[pointer number]`
      - 서버에 port 주어진 경우 : `[hostname]:[port]-[pointer number]`
  - MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY
    - 해싱에 사용되는 서버 노드 포인터 키 구성이 다음과 같습니다.
      - zookeeper를 사용하는 경우 : `[hostname]:[port]-[pointer number]`
      - zookeeper를 사용하지 않는 경우 : `/[hostname]:[port]-[pointer number]`
  - MEMCACHED_DISTRIBUTION_CONSISTENT_WEIGHTED
    - ketama weight가 true로 설정됩니다.

## ketama weight
- continuum hash ring 구성 시 서버 노드 포인터 개수에 대한 가중치 값입니다.
- 초기 default 값
  - libmemcached : `false`
  - arcus : `true`

- `memcached_behavior_set` 함수를 활용하여 설정이 가능합니다.

  ```c
  memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, weight = true/false)
  ```
- weight의 설정에 따라 continuum hash ring 구성 방식이 달라집니다.
  - weight == true
    - 기본 서버 노드 포인터 개수 : 160개
    - 서버마다 서로 다른 포인터 개수 지정 가능
    - hash 알고리즘 : md5 (base_hash 관계없이 수행)
  - wehgit == false
    - 기본 서버 노드 포인터 개수 : 100개 
    - 서버마다 서로 다른 포인터 개수 지정 불가
    - hash 알고리즘 : base_hash (지정된 알고리즘)
- weight 설정 시, 자동으로 distribution type이 변경되는 문제가 있습니다.
  - 최신 libmemcached weight 설정에 대한 로직은 아래와 같습니다.
    ```c
    case MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED: {
        if (bool(data) == false) {
          return memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_KETAMA, true);
        }

        (void) memcached_behavior_set_key_hash(ptr, MEMCACHED_HASH_MD5);
        (void) memcached_behavior_set_distribution_hash(ptr, MEMCACHED_HASH_MD5);
        /**
          @note We try to keep the same distribution going. This should be deprecated and rewritten.
        */
        return memcached_behavior_set_distribution(ptr, MEMCACHED_DISTRIBUTION_CONSISTENT_WEIGHTED);
    }
    ```
    - 현재 사용중인 distribution 방식에 관계 없이 무조건 `CONSISTENT_WEIGHTED` 혹은 `CONSISTENT_KETAMA`로 변경됩니다.
    - arcus에서 사용하는 `KETAMA_SPY` type에서 weight를 주고 싶을 시
      1. 먼저 weight를 true로 변경하여 distribution type을 `CONSISTENT_WEIGHTED`로 변경
      2. 그 다음 distribution type을 변경하여 `KETAMA_WEIGHT`로 변경
    - 이 과정에서 distribution type이 2번 변경되어 continuum hash ring을 두 번 구성하게 됩니다.


## 참조

### arcus c client init
- do_arcus_init 함수 일부 코드
  - 사용자가 서버 모델 초기화 메소드로 `arcus_connect` 함수 호출 시 실행되는 함수입니다.
```c
static inline arcus_return_t do_arcus_init(memcached_st *mc, ...)
  /* code */
  memcached_behavior_set(mc, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, 1);
  memcached_behavior_set(mc, MEMCACHED_BEHAVIOR_DISTRIBUTION,    MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY);
  memcached_behavior_set_key_hash(mc, MEMCACHED_HASH_MD5);
```
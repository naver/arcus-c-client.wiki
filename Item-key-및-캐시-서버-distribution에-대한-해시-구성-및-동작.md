해당 문서는 C Client에서 서버 클러스터 환경 내 Item key 분배 방식에 대한 내용입니다.

- C Client에서는 10가지의 해시 알고리즘이 존재합니다. 이 해시 알고리즘은 [base_hash](#base_hash), [distribution_hash](#distribution_hash)를 지정할 때 활용됩니다.

- 서버 클러스터의 distribution 방식의 경우 7가지의 [distribution type](#distribution-type)을 지정할 수 있습니다. 그 중 4가지 방식이 consistent hash ring을 구성하게 됩니다.

- consistent hash ring 구성 시 [ketama weight](#ketama-weight)를 줌으로써 생성되는 서버마다의 노드 포인트 수를 다르게 지정할 수 있습니다.

## Hash Function 지정
### base_hash
- Item을 서버 클러스터로 분배하기 위해 해싱할 때 base_hash를 활용합니다. 
- Default
  - libmemcached : `one at a time`
  - arcus : `md5` [<sup>1\)</sup>](#1-arcus-c-client-init)
- 관련 함수

  ```c
  memcached_return_t memcached_behavior_set_key_hash(memcached_st *ptr, memcached_hash_t type)
  ```
  - type 인자를 통해 주어진 Item key에 대해 hash function을 지정합니다. type은 아래와 같습니다.

    ```c
      MEMCACHED_HASH_DEFAULT, // One at a time
      MEMCACHED_HASH_MD5,
      MEMCACHED_HASH_CRC,
      MEMCACHED_HASH_FNV1_64,
      MEMCACHED_HASH_FNV1A_64,
      MEMCACHED_HASH_FNV1_32,
      MEMCACHED_HASH_FNV1A_32,
      MEMCACHED_HASH_HSIEH,
      MEMCACHED_HASH_MURMUR,
      MEMCACHED_HASH_JENKINS, // Lookup3
      MEMCACHED_HASH_CUSTOM,
      MEMCACHED_HASH_MAX, // It is used for error
    ```
    - `MEMCACHED_HASH_DEFAULT` 와 `MEMCACHED_HASH_JENKINS` 는 서로 다른 해시 함수입니다.
      - `MEMCACHED_HASH_DEFAULT` 는 Jenkins hash 함수 중 하나인 one at a time 해시를 사용합니다.
      - `MEMCACHED_HASH_JENKINS` 는 Jenkins hash 함수 중 하나인 lookup3 해시를 사용합니다.

### distribution_hash
- distribution_hash는 실제 활용되고 있지 않습니다.
- Default
  - libmemcached : `one at a time`
  - arcus : `md5`
- 관련 함수

  ```c
  memcached_return_t memcached_behavior_set_distribution_hash(memcached_st *ptr, memcached_hash_t type)
  ```
## Distribution 방식
### distribution type
- item key에 대한 서버 클러스터 내에 distribution 방식에 대한 설정입니다.
- Default
  - libmemcached : `MEMCACHED_DISTRIBUTION_MODULA`
  - arcus : `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY`

- 관련 함수
  - `memcached_behavior_set` 함수를 활용하여 설정이 가능합니다.

    ```c
     memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_DISTRIBUTION, type)
    ```
- 전체 type은 아래와 같습니다. ([부록 : libmemcached에서의 0.53 버전까지의 Distribution](https://github.com/naver/arcus-c-client/wiki/libmemcached에서의-0.53-버전까지의-Distribution))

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

- 전체 distribution type 중 consistent hash ring을 구성하는 type은 아래와 같으며, distribution type과 ketama-weight 값에 따라 구성 결과가 달라지게 됩니다.
  - `MEMCACHED_DISTRIBUTION_CONSISTENT`
    - 해당 방식의 distribution 동작 방식은 KETAMA와 동일합니다.
    - 동일 동작의 이유에 대하여 정확한 정보는 아니나 [docs/man/memcached_behavior_get.3](https://github.com/naver/arcus-c-client/blob/cfe538c2294f9c600da29061429deb6693036c78/docs/man/memcached_behavior_get.3#L126C4-L126C4) 에서 관련 내용이 적혀있습니다.
      ```
      Currently MEMCACHED_DISTRIBUTION_CONSISTENT is an alias for the value MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA.
      ```
  - `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA`
    - 서버 노드 포인트 [<sup>2\)</sup>](#2-서버-노드-포인트) 생성을 위해 해싱되는 문자열 구성이 다음과 같습니다.
      - (서버 당 생성되는 노드 포인트 개수는 [ketama weight](#ketama-weight)를 참조바랍니다.)
      - 서버가 default port(11211)을 사용하는 경우
        - `ketama.weight == false` : [hostname]-[1~100]
        - `ketama.weight == true` : [hostname]-[1~40] [<sup>3\)</sup>](#3-구성에-필요한-문자열이-40개인-이유)
      - 서버에 port(11211 제외) 가 주어진 경우
        - `ketama.weight == false` : [hostname]:[port]-[1~100]
        - `ketama.weight == true` : [hostname]:[port]-[1~40]
  - `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY`
    - 서버 노드 포인트 생성을 위해 해싱되는 문자열 구성은 다음과 같습니다.
      - zookeeper를 사용하는 경우
        - `ketama.weight == false` : [hostname]:[port]-[0~99]
        - `ketama.weight == true` : [hostname]:[port]-[0~39]
      - zookeeper를 사용하지 않는 경우
        - `ketama.weight == false` : /[hostname]:[port]-[0~99] [<sup>4\)</sup>](#4-문자열-구성에-가-붙은-이유)
        - `ketama.weight == true` : /[hostname]:[port]-[0~39]

  - `MEMCACHED_DISTRIBUTION_CONSISTENT_WEIGHTED`
    - ketama weight가 true로 설정됩니다.
    - 서버 노드 포인트 생성을 위해 해싱되는 문자열 구성이 다음과 같습니다.
      - 서버가 default port(11211)을 사용하는 경우 : [hostname]-[1~40]
      - 서버에 port 주어진 경우 : [hostname]:[port]-[1~40]
  - distribution type 에 따라 결정된 문자열들을 해싱하여 하나의 array에 넣습니다. 그 다음, 해시값 순으로 정렬 [<sup>5\)</sup>](#5-consistent-hash-ring-구성을-위한-정렬-중-동일-해시값-존재-시) 하여, consistent hash ring을 구성합니다.
    - Item을 클러스터 내 서버로 분배될 때, consistent hash ring에서 해싱된 Item key 기준으로 이진 탐색하여 알맞은 서버를 찾게됩니다. 

### ketama weight
- consistent hash ring 구성 시 각 서버마다의 포인트 개수에 대한 가중치 값입니다.
- Default
  - libmemcached : `false`
  - arcus : `true`
- weight 값에 대한 서버가 갖는 포인트 수는 아래와 같습니다.
  - pointer_per_server = $\frac{weight_{host} \times {n_{s}} \times {160}}{weight_{total}}$
  - $weight_{host}$  = 해당 서버가 갖는 weight 값 (_uint32_t_)
  - $weight_{total}$ = 클러스터 내 서버들이 갖는 weight의 총합 (_uint64_t_)
  - $n_{s}$    = 클러스터 내 서버들의 개수 (_uint32_t_)

- `memcached_behavior_set` 함수를 활용하여 설정이 가능합니다.

  ```c
  memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, weight = true/false)
  ```

- weight의 설정에 따라 consistent hash ring 구성 방식이 달라집니다.

  - `weight == true`
    - 기본 포인트 개수 [<sup>6\)</sup>](#6-기본-포인트-개수) : 160개
    - 서버마다 서로 다른 포인트 개수 지정 가능
    - hash 알고리즘 : md5 (base_hash 관계없이 수행)

  - `wehgit == false`
    - 기본 포인트 개수 : 100개
    - 서버마다 서로 다른 포인트 개수 지정 불가
    - hash 알고리즘 : base_hash (지정된 알고리즘)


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

### 2) 서버 노드 포인트
- consistent hash ring을 구성하는 요소들을 의미합니다.
- 서버 노드 포인트는 2가지 정보를 갖고 있습니다.
  - 클러스터에서 각 서버를 구분하는 인덱스 값
  - 서버의 IP, Port, 그리고 각 문자열을 구분하는 숫자를 조합하여 만든 고유 문자열을 해싱한 값(hash data)
- libmemcached 에서 이를 가리키는 말로 '포인터' 라는 용어를 사용하고 있습니다.

### 3) 구성에 필요한 문자열이 40개인 이유
- ketama weight가 true인 경우, 무조건 md5 hash를 활용하게 됩니다.
- md5 해싱 결과는 128 bit 이고, consistent hash ring 구성을 위한 hash data는 32bit이므로 하나의 해시값로부터 4개의 포인트를 얻을 수 있습니다.
- 클러스터 내 weight가 모두 동일하면, 하나의 서버 노드는 160개의 포인트를 가지므로 40개의 문자열만 만들면 됩니다.

### 4) 문자열 구성에 '/'가 붙은 이유
- KETAMA_SPY type은 spymemcached 의 동작 방식을 따라가기 위함
- spymemcached 에서의 서버 노드 포인터 구성을 위한 문자열 생성 방식
  - 2.5rc1 버전 이전 : /[hostname]:[port]-[0~39 or 99]
  - 2.5rc2 버전 이후 : [hostname]:[port]-[0~39 or 99]
- arcus-java-client는 spymemcached 2.6rc1 버전 기반

### 5) consistent hash ring 구성을 위한 정렬 중 동일 해시값 존재 시
- 해당 hash data를 만든 두 서버의 hostname, port를 strcmp 함수를 활용하여 비교합니다.

### 6) 기본 포인트 개수
- 클러스터 내 weight가 모두 동일하거나 weight가 설정되지 않아 서버마다의 포인트 수가 동일한 경우를 의미합니다. 
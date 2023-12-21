## Distribution type 변천사
- 0.13 버전 : distribution type 등장
  - `MEMCACHED_DISTRIBUTION_MODULA`
  - `MEMCACHED_DISTRIBUTION_CONSISTENT`
    - 해당 버전에서는 ketama가 아닌 wheel 이라는 자료구조를 사용
    - 배열에서 서버마다 특정 칸만큼 순서대로 포인트를 가짐
      - ex) 3개의 서버(0, 1, 2)가 존재 시
      - 0 0 0 1 1 1 2 2 2 0 0 0 1 1 1. ...
- 0.20 버전 : KETAMA, WHEEL type 추가
  - `MEMCACHED_DISTRIBUTION_CONSISTENT_WHEEL`
    - 이전 버전의 MEMCACHED_DISTRIBUTION_CONSISTENT의 동작 방식
  - `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA`
    - 현재의 weight 없는 KETAMA와 유사
    - `MEMCACHED_DISTRIBUTION_CONSISTENT` 의 동작 방식을 KETAMA로 변경
- 0.23 버전 : WHEEL type 제거 및 KETAMA 방식에 weight 기능 추가
  - ~`MEMCACHED_DISTRIBUTION_CONSISTENT_WHEEL`~
  - weight 기능
    - memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, true/false) 함수로 변경
    - distribution type을 `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA`로 변경
- 0.25 버전 : RANDOM type 추가
  - `MEMCACHED_DISTRIBUTION_RANDOM`
- 0.35 버전 : KETAMA_SPY type 추가
  - `MEMCACHED_DISTRIBUTION_CONSISTENT_KETAMA_SPY` 
- 0.51 버전 : CONSISTENT_WEIGHTED, VIRTUAL_BUCKET type 추가
  - `MEMCACHED_DISTRIBUTION_CONSISTENT_WEIGHTED`
  - `MEMCACHED_DISTRIBUTION_VIRTUAL_BUCKET`

## BEHAVIOR_KETAMA vs BEHAVIOR_KETAMA_WEIGHT

MEMCACHED_BEHAVIOR_KETAMA
- memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_KETAMA, true / false)
  - ~ v0.15 : 별다른 기능 X
  - v0.20 ~ : 
    - true : distribution type을 KETAMA로 변경
    - false : distribution type을 MODULA로 변경
    - consistent hash 재구성

MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED
- memcached_behavior_set(ptr, MEMCACHED_BEHAVIOR_KETAMA_WEIGHTED, true / false)
  - v0.23 ~
    - 무조건 distribution type을 KETAMA로 변경
    - weight 값(true / false)만 변경
    - consistent hash 재구성
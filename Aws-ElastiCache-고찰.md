> 본 문서는 Aws ElastiCache를 적용하면서 고찰한 내용을 기록한 문서입니다.

# Aws ElastiCache를 고민한 이유

Redis를 이용하면서 별도의 관리 머신이 필요하다고 판단이 되었습니다. 그리하여 관련 서비스를 찾는 도중 "Aws ElastiCache"와 "Aws MemoryDB for Redis"를 발견하였습니다.

# ElastiCache vs MemoryDB for Redis

ElastiCache와 MemoryDB for Redis 모두 인메모리 DB를 제공하여 캐싱을 적용합니다. 그리하여 빠른 읽기 속도를 보장합니다.

차이점으로는 ElastiCache는 단순한 캐시를 도와주지만, MemoryDB for Redis는 내구성과 Redis 호환성을 제공해주는 서비스입니다.

# ElastiCache를 선택한 이유

이유는 3가지가 있습니다.

1. 비용 : MemoryDB for Redis 서비스는 매우 가격이 높았습니다. 취준생의 입장으로 해당 서비스를 이용하는 것에 부담을 느꼈습니다.

2. 내구성 : 캐싱을 하는 데이터는 별도의 disk에 저장이 되어있습니다. 그래서 내구성에 대한 고민을 하지 않아도 된다고 판단을 하였습니다.

3. 속도 : 속도적인 측면만 보았을 때, "ElastiCache"가 더 빠르다고 알고있습니다. 그리하여 "ElastiCache"를 선택하였습니다.

> 결론적으로 말씀드리자면, MemoryDB for Redis가 제공해주는 별도의 기능을 사용할 이유가 없었습니다. 그리하여 ElastiCache를 사용하였습니다.

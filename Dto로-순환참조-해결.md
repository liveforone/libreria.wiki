# 결국에 정답은 Dto다..

## 사건 경위
* 해당 프로젝트의 모든 엔티티에는 연관관계가 있다.(리드미의 ERD 참조)
* 양방향 연관관계는 없지만 단방향 연관관계로 필요한 엔티티 끼리 맺어져 있다.
* 기본적으로 나는 엔티티를 직접 리턴하는 방법을 사용했다.(편해서)
* 엔티티를 json으로 직렬화 하는 과정에서 순환 참조문제가 발생하였다.
* JsonBackReference 어노테이션으로 일단 손을 썻지만,
* 찜찜한 느낌이 계속들었고, 확장성과 완벽한 순환참조 해결을 위해서 Dto로 리턴하기로 마음 먹는다.

## 기본 전략
* Request Dto가 아닌 Response Dto는 필드에 연관관계를 넣지 않는다.
* 엔티티를 Dto로 변환하는 함수는 컨트롤러가 아닌 서비스단에 놓는다.
* 한 서비스 로직을 하나의 컨트롤러에서만 사용하지 않기 때문이다.(기호에 맞게)
* 일반적인 반환 타입으로는 (1)엔티티 하나, (2)리스트, (3)페이지 형식이 있다.
* 자료구조에 맞게 바꾸어서 리턴한다.
* 각 서비스단의 메소드들은 해당 함수를 리턴 형식에 맞게 호출해서
* 컨트롤러단에 dto형태로 리턴한다.(엔티티 형태로 리턴하여 컨트롤러에서 변환하는 것이 아니라 반대이다.)
* 서비스 메소드 중에서는 한개의 엔티티를 리턴하는 경우 연관관계 참조를 위해서 엔티티를 직접 리턴하는 메소드를 작성한다.
* 해당 메소드는 절대로 화면에 뿌려서는 안되며 해당 엔티티의 연관관계에서 가져오고 싶은 데이터만 가져오는 것으로 한다.

## Item
### 편의메소드1 - 리스트
```
public List<ItemResponse> entityToDtoList(List<Item> itemList) {
    List<ItemResponse> dtoList = new ArrayList<>();

    for (Item item : itemList) {
        ItemResponse itemResponse = ItemResponse.builder()
                .id(item.getId())
                .title(item.getTitle())
                .content(item.getContent())
                .author(item.getAuthor())
                .saveFileName(item.getSaveFileName())
                .category(item.getCategory())
                .remaining(item.getRemaining())
                .year(item.getYear())
                .good(item.getGood())
                .build();
        dtoList.add(itemResponse);
    }
    return dtoList;
}
```
### 편의메소드2 - 페이징
```
public Page<ItemResponse> entityToDtoPage(Page<Item> itemList) {
    return itemList.map(m -> ItemResponse.builder()
            .id(m.getId())
            .title(m.getTitle())
            .content(m.getContent())
            .author(m.getAuthor())
            .saveFileName(m.getSaveFileName())
            .category(m.getCategory())
            .remaining(m.getRemaining())
            .year(m.getYear())
            .good(m.getGood())
            .build()
    );
}
```
### 편의메소드3 - 엔티티 한개
```
public ItemResponse entityToDtoDetail(Item item) {
    return ItemResponse.builder()
            .id(item.getId())
            .title(item.getTitle())
            .content(item.getContent())
            .author(item.getAuthor())
            .saveFileName(item.getSaveFileName())
            .category(item.getCategory())
            .remaining(item.getRemaining())
            .year(item.getYear())
            .good(item.getGood())
            .build();
}
```
### 게시글 한개 조회의 경우 - 직접리턴 예시
* 참조를 해서 원하는 데이터(작성자)를 가져와야 하기에 엔티티를 리턴하는 메소드를 호출한다.
* 화면에는 엔티티를 직접 리턴하면 필요하지 않은 정보와 민감한 유저정보가 노출되고, 순환참조가 발생하므로 dto를 가져오는 메소드를 호출한다.
```
String user = principal.getName();
Map<String, Object> map = new HashMap<>();

Item entity = itemService.getItemEntity(id);  //엔티티 직접리턴
String writer = entity.getUsers().getEmail();  //엔티티에서 작성자(유저) 추출

ItemResponse item = itemService.getDetail(id);  //dto리턴

map.put("user", user);
map.put("body", item);
map.put("writer", writer);

return ResponseEntity.ok(map);
```
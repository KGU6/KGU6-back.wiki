# 이슈 상황
프론트 서버에서 이미지와 텍스트 또는 JSON을 포함하는 list가 담긴 복잡한 API가 존재했다.
처음에는 밑과 같은 api를 설계했다.
```json
{
  "title": "여행기 제목",
  "startDate": "2024-09-25",
  "endDate": "2024-09-26",
  "mainPlace": 대표 이미지 파일,
  "placeContent": [
    {
      "placeName": "장소1",
      "content": "장소1 설명",
      "cloud": "RED",
      "lat": 37.123456,
      "lng": 127.123456,
      "images": [
                     이미지 파일1, 2
                ]
    },
    {
      "placeName": "장소2",
      "content": "장소2 설명",
      "cloud": "BLUE",
      "lat": 37.654321,
      "lng": 127.654321,
      "images": [
                     이미지 파일1, 2
                ]
    }
  ],
  "keywords": [
    "#여행",
    "#휴가"
  ]
}
```

# 이슈 원인 파악
이를 자바에서 객체처럼 받아오는 것은 충분히 말이 되는 상황이기에 그대로 코드를 작성하였으나 POSTMAN 같은 툴로 요청을 보낼때 어떻게 하더라도 작업이 쉽지 않았다.
POSTMAN의 경우 JSON에서 지원하는 배열과 같은 형태의 데이터는 이름을 같게해서 여러번 넣으면 해당 필드가 list로 들어가게 된다. 그러나 이런식으로 복잡한 하나의 장소에 대한 내용이 placeContent에 들어가는건 불가능했다.

-> 자바에서는 객체 속의 객체와 같은 느낌이지만, 통신입장에서 form 속에 form들로 된 리스트 컨텐츠는 말이 안된다.

아무튼 이런식으로 이미지와 텍스트 데이터를 하나의 api에 담기 위해서는 Content Typed으로 multipart/form-data을 사용해야했다. 이것은 알고 있었으나, 우리가 해당 폼 형태가 list를 지원한다는 사실만 가지고 API명세를 잘못 계획안 것이였다.

multipart/form-data의 경우 TEXT와 image가 들어오면 특별한 구분자를 통해 데이터를 분리해서 함께 보내주는 것이다.

밑이 예시이다.
```
-----011000010111000001101001
Content-Disposition: form-data; name="mainImage"

image.jpg(이미지 파일)
-----011000010111000001101001
Content-Disposition: form-data; name="email"
```
이때 list를 지원하긴 하지만 text이면 text/plain, xml이면 text/xml, jpg이미지면 image/jpeg 등 이런 타입에 따라서 list를 만들어주는 정도까지만 지원한다. 즉 복합적으로 여러 타입이 섞인 장소같은 경우 list로 만들 수 없다.

# 이슈 해결
우리는 이를 극복하기 위해 json 타입과 image 타입의 타입 두개를 두고 서로 데이터가 섞이지 않게 API를 재설계 했다.
```
POST /api/core/travelog/ HTTP/1.1
Host: your-api-endpoint.com
Content-Type: multipart/form-data; boundary=---011000010111000001101001

-----011000010111000001101001
Content-Disposition: form-data; name="mainImage"

image.jpg(이미지 파일)
-----011000010111000001101001
Content-Disposition: form-data; name="email"

example@example.com
-----011000010111000001101001
Content-Disposition: form-data; name="travelog"


{
  "title": "여행기 제목",
  "startDate": "2024-09-25",
  "endDate": "2024-09-26",
  "mainPlace": "mainPlace",
  "placeContent": [
    {
      "placeName": "장소1",
      "content": "장소1 설명",
      "cloud": "RED",
      "lat": 37.123456,
      "lng": 127.123456
    },
    {
      "placeName": "장소2",
      "content": "장소2 설명",
      "cloud": "BLUE",
      "lat": 37.654321,
      "lng": 127.654321
    }
  ],
  "keywords": [
    "#여행",
    "#휴가"
  ]
}

-----011000010111000001101001
```
이제 json과 이미지 부분이 분리되어 추후 json의 적당한 위치에 이미지를 넣어서 처리해주는 정상적인 요청이 되었다. 타입이 섞이지 않았기에 이미지 리스트를 사용하는게 가능하다.

# 느낀 점
해당 오류에서 많은 시간을 쓰게 되었는데 다음부터는 추상화된 통신과정에 대해서 조금더 확실히 알아둘 필요가 있어보인다.

또한 폼데이터를 보내는 POSTMAN의 요청에서 list는 어떻게 사용하는지 모르는 이슈가 있었다. 이는 단순히 같은 이름으로 여러번 넣어서 극복할 수 있고 item[0].field 와 같은식으로 접근도 가능하다고 한다.
TypeOrmModule을 단독으로 import 할 경우 정적인 모듈이라 로드 순서가 빨라 providers 배열과 exports 배열이 비어있어 DI 오류가 발생한다. 

하지만 아래와 같이 하면 나중에 로드된 providers와 exports의 정보가 TypeOrmModule에 담겨있게 된다.

따라서 모든 것이 제대로 임포트 된다.

```ts
@Module({
  imports: [
    TypeOrmModule.forFeature([
      AdminRepository,
      PostRepository,
      ProfileRepository,
      UserRepository,
    ]),
  ],
  exports: [TypeOrmModule],
})
export class OrmModule {}
```

해석하면 다음과 같다. 


결과적으로 동적 모듈은 Repository<T> 또는 커스텀으로 만든 Repository가 providers와 exports에 저장되는 것이다. 그런데 문제는 서버 시작 시, 바로 저장되는 게 아니라 동적으로 OrmModule이 로드된 순간에 한 번 로드 된다 (싱글턴이기 때문이다)

<img width="726" alt="image" src="https://user-images.githubusercontent.com/13586185/158629517-a8ccdbe7-dd04-4bac-9dee-ae24bc13de3c.png">

위는 `@nestjs/typeorm`에 있는 내용을 해석한 것이다.

아니면 아래와 같은 식으로 할 수도 있다. 

```ts
export const dynamicOrmModule = TypeOrmModule.forFeature([
  AdminRepository,
  PostRepository,
  ProfileRepository,
  UserRepository,
]);
```

이 모듈을 imports에 추가하면 `@EntityRepository`를 통해 주입된 Repository를 Service 파일에서 `@InjectRepository`를 통해 고유한 RepositoryToken 값을 검색하여 NestJS의 `injector`? `instance-loader`?에서 찾을 수 있게 되면서 DI에 성공하게 된다.

@InjectRepository는 내부적으로 getRepositoryToken 함수로 만든 키 값으로 NestJS 고유 기능인 @Inject 데코레이터를 호출하여 DI할 Repository를 찾게 된다. 

<img width="1287" alt="image" src="https://user-images.githubusercontent.com/13586185/158628354-b9133067-eb6e-43bd-bf23-eb52e74d6f60.png">

제대로된 책이 없는 현 상황에서 공식 문서만 보고 전체적인 통찰력을 얻기는 많이 힘들기 때문에 소스 코드를 직접 분석할 수 밖에 없었다. 수 많은 써드 파티 라이브러리들이 동적 모듈로 구성되어있기 때문에 시간 내어 이들 소스를 뜯어서 라도 제대로 공부하는 것이 좋을 것이다. 

저장소를 클론하여 Visual Studio Code를 통해 정의를 추적하는 식으로 코드를 알아볼 수 있다. 

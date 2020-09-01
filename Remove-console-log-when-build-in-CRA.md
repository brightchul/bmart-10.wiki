# CRA로 만든 React 프로젝트 빌드 시에 console.log 삭제하기

> 배포 프로젝트에 불필요한 console 명령을 삭제합니다.

## node_modules 내부 webpack.config.js 변경

node_modules/react-scripts/config/webpack.config.js

```javascript
module.exports = {
  optimization: {
    minimizer: [
      new TerserPlugin({
        sourceMap: true, // Must be set to true if using source-maps in production
        terserOptions: {
          compress: {
            drop_console: true, // console 관련 명령을 없애기 위해 해당 내용을 추가합니다.
          },
        },
      }),
    ],
  },
};
```

위 명령을 실행하는 경우 build 시에 console 관련 내용이 삭제됩니다.

## process.env.NODE_ENV 를 이용

build 시에는 process.env.NODE_ENV가 'production'가 됩니다.

따라서 logger 함수를 따로 만들고 아래와 같은 내용을 추가합니다.

```javascript
const ConsoleHelper = (data) => {
  if (process.env.NODE_ENV === 'production') return;
  console.log(data);
}

export default ConsoleHelper;
```

만약 테스트 용으로 console을 사용할 일이 있는 경우 위 함수를 import 해서 사용합니다.

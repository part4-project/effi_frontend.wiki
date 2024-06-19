# WebSocket
## Stomp.js
- 규격을 갖춘 메시지를 보낼 수 있는 텍스트 기반 프로토콜
- publisher, broker, subscriber를 따로 두어 처리하는 pub/sub구조
- 연결시에 헤더를 추가하여 인증 처리 구현이 가능
- stomp 스펙에 정의한 규칙만 잘 지키면 여러 언어 및 플랫폼 간 메세지를 상호 운영가능
## Sock.js
웹소켓을 지원하지 않는 브라우저에서도 웹소켓이 사용 가능하게 해주며
stomp.js는 websocket위에서 동작하는 프로토콜로써 클라이언트와 서버가 전송할 메세지의 유형, 형식, 내용들을 정의하는 매커니즘

### 소켓 연결
```javascript
// use-socket.ts
import { useEffect, useRef, useState } from 'react';
import { Client } from '@stomp/stompjs';
import SockJS from 'sockjs-client';

const useSocket = () => {
  const stompClientRef = useRef<Client>(); // Client를 담을 변수
  const [isConnected, setIsConnected] = useState<boolean>(false); // 연결상태

  useEffect(() => {
    const sock = new SockJS('https://api.effi.club/signal/connect'); // WebSocket 엔드포인트
    const stompClient = new Client({ webSocketFactory: () => sock });

    stompClientRef.current = stompClient;

    stompClient.onConnect = () => { // 연결이 성공하면 실행할 콜백 함수
      console.log('STOMP 연결됨');
      setIsConnected(true);
    };

    stompClient.onDisconnect = () => { // 연결이 끊키면 실행할 콜백 함수
      console.log('STOMP 연결 끊어짐');
      setIsConnected(false);
    };

    stompClient.activate(); // 연결시도

    return () => {
      if (stompClient.connected) {
        console.log('자동해제');
        stompClient.deactivate(); // 연결해제
      }
    };
  }, []);

  return { stompClientRef, isConnected };
};

export default useSocket;
```

### 채팅관련 소켓
```javascript
/* eslint-disable no-unused-vars */
import { useCallback, useEffect, useState } from 'react';
import { TUserInfoRes } from '@api/user/user-request.type';
import { QUERY_KEY } from '@constants/query-key';
import { SOCKET_TYPE } from '@constants/socket-type';
import { TChatSocketType } from '@pages/meeting-room/types';
import { IMessage } from '@stomp/stompjs';
import { useQueryClient } from '@tanstack/react-query';
import useSocket from './use-socket';

const useChatSocket = (meetingId: number) => {
  const { stompClientRef: chatSocketClient, isConnected } = useSocket(); // 소켓연결
  const [chatSocketList, setChatSocketList] = useState<TChatSocketType[]>([]); // 서버에서 받은 소켓메세지 저장 할 배열
  const userInfo = useQueryClient().getQueryData<TUserInfoRes>([QUERY_KEY.userInfo]); // 현재 로그인된 유저(자신) 정보 가져오기

  const sendMessage = useCallback( // 서버에 메세지 전송하는 함수
    (type: string, message: string) => {
      const messageObject = {
        type: type, // SessionMessageType에 따라 적절한 값을 설정
        userId: userInfo?.id, // 실제 사용자 ID 값
        meetingId: meetingId, // 회의 ID 값
        message: message, // 원하는 메시지
        timeStamp: new Date().toISOString(), // 현재 시각 ISO 문자열 형식으로
      };

      if (chatSocketClient?.current?.connected) { // 연결되어있는지 체크
        chatSocketClient.current.publish({ // 서버에 messageObject전달(각 유저들에게 뿌려질 메세지)
          destination: `/signal/pub/meeting/${meetingId}/${type.toLowerCase()}`,
          body: JSON.stringify(messageObject),
        });
        console.log('Message sent to server:', messageObject);
      } else {
        console.error('WebSocket 연결이 필요합니다.');
      }
    },
    [chatSocketClient, meetingId, userInfo],
  );
  const handleReceivedMessage = (message: IMessage) => { // 서버에서 메세지를 받으면 실행시킬 콜백함수
    const msg = JSON.parse(message.body);
    console.log('서버로부터 메시지 수신:', msg);
    setChatSocketList((prevData) => [...prevData, msg]); // 받은 소켓메세지 저장
  };
  useEffect(() => {
    if (isConnected && chatSocketClient.current) { // 소켓연결상태 체크
      const client = chatSocketClient.current;
      const subscription = client.subscribe(`/signal/sub/meeting/${meetingId}/chat`, handleReceivedMessage); // 구독할 주제 설정 및 콜백함수 설정

      sendMessage(SOCKET_TYPE.ENTER, `${userInfo?.nickname} 님이 입장하셨습니다`); // 입장했다는 메세지 전송

      return () => {
        subscription.unsubscribe(); // 클린업으로 구독 해제
        sendMessage(SOCKET_TYPE.LEAVE, `${userInfo?.nickname} 님이 퇴장하셨습니다`); // 퇴장했다는 메세지 전송
      };
    }
  }, [isConnected, chatSocketClient, meetingId, sendMessage, userInfo]);

  return { sendMessage, chatSocketList }; // 서버에 메세지를 보낼 수 있도록 함수와 메세지리스트 리턴
};

export default useChatSocket;

```
### 서버에서 소켓으로 보내주는 메세지
```javascript
// 본인포함 유저가 보낸 데이터를 그대로 소켓 연결되어있는 유저들에게 브로드캐스트
{
  type: 'ENTER' | 'CHAT' | 'LEAVE', // 메세지 유형
  userId: number, // 실제 사용자 ID 값
  meetingId: number, // 회의 ID 값
  message: string, // 원하는 메시지
  timeStamp: string, // 현재 시각 ISO 문자열 형식으로
};
```
### 현재 프로젝트에 적용된 flow
1. 채팅방 컴포넌트에서 useChatSocket()으로 소켓 연결과 동시에 sendMessage함수 가져오기
2. 소켓메세지 리스트를 map돌리며 채팅 컴포넌트 렌더링하면서 socket메세지를 prop으로 넘기기
3. userHOC를 통해 socket에 userId를 이용해서 해당 유저 정보를 prop으로 넘기기
4. 메세지 타입에 따라 본인이 보낸건지에 따라 다르게 보여지도록 UI컴포넌트 작성
<br>

# WebRTC

별도의 플러그인 없이 실시간 소통이 가능하도록 만들어주는 기술이다. 기존에는 스카이프, 구글 행아웃을 설치해야 했으나 webRTC를 사용하면 크롬 등의 브라우저에서 바로 실시간 소통을 사용할 수 있다.

### 통신 방식

- P2P (Peer to Peer) : 두 단말이 서로 1:1 통신하는 방식
- MCU, SFU : 대규모 서비스를 구축할 때 사용하는 방식, 중앙 서버를 두어 트래픽 중계하도록 함

두 기기가 실시간 소통을 하기 위해선 다음과 같은 사항이 필요하다.

1. 기기의 스트리밍 오디오 / 비디오 / 데이터를 가져올 수 있을 것
2. 소통하고자 하는 기기의 IP 주소와 포트 등 **네트워크 데이터**가 필요
3. 에러 보고, 세션 초기화를 위해 **신호 통신을 관리**해야 함
4. 서로 소통할 수 있는 해상도인지, 코덱은 맞는지 capability 정보 교환
5. 실제 연결을 맺음
6. 이후 스트리밍 오디오 / 비디오 / 데이터를 주고 받을 수 있어야 함.

이를 위해 WebRTC는 다음 API를 제공한다.

- `MediaStream` : 사용자의 카메라 혹은 마이크 등 input 기기의 데이터 스트림에 접근한다.
- `RTCPeerConnection` : 암호화/ 대역폭 관리 기능. 오디오 / 비디오 연결을 한다.
- `RTCDataChannel` : 일반적인 데이터 P2P 통신

이는 위 사항의 일부만 만족시키므로, 나머지는 **`Signaling`** 이라는 과정으로 관리한다

즉, WebRTC를 사용한 통신은 두 갈래로 설명할 수 있다.

- Signaling을 통해 통신할 peer 간 정보를 교환한다 (네트워크 정보, capability 정보, 세션 수립 등)
- WebRTC를 사용해 연결을 맺고, peer 기기에서 데이터를 가져와 교환

<br>

# 시그널링(Signaling)

WebRTC는 브라우저 간에 스트리밍 데이터를 교환하기 위해 `RTCPeerConnection`를 사용한다. 그리고 통신 조정 및 메시지를 컨트롤 하는 메커니즘인 `시그널링`을 필요로 한다. (즉 시그널링은 통신을 조율할 메시지를 주고 받는 일련의 과정을 의미)

시그널링의 역할은 다음과 같다.

- Session control messages: 통신의 초기화, 종료, 그리고 에러 리포트
- Network configuration : 외부에서 보는 내 컴퓨터의 IP 주소와 포트
- Media capabilites : 내 브라우저와 상대 브라우저가 사용 가능한 코덱, 그리고 해상도

위 작업은 스트리밍이 시작되기 전에 완료되어야 한다. 구체적으로 살펴보면 아래와 같다.

1. 네트워크 정보 교환 Network configuration
    - ICE 프레임워크를 사용해서 서로의 IP 와 포트를 찾는 과정
    - candidate 에 서로를 추가
2. 미디어 정보 교환 Media Capabilities
    - 미디어 정보 교환은 offer 와 answer 로직으로 진행
    - 형식은 SDP(Session Description Protocol)

시그널링을 성공적으로 마치면, 실제 데이터(미디어, 영상, 음성 등)는 P2P 또는 중계서버를 거쳐서 통신하게 된다.

<br>

# 서버의 역할


P2P로만 WebRTC 연결을 한다고 해도 서버가 필요한 경우가 있고 이 기술에서 서버는 다음과 같은 역할을 한다.

- 사용자 탐색과 통신 / Signaling
- NAT / 방화벽 탐색
- Peer to Peer 통신 서버 시 중계서버

> NAT(Network Address Translation) 은 기기에 공인 IP를 부여하는 기술이다. 라우터에 설정하는데, 라우터는 공인 IP 를 갖고, 라우터에 연결된 모든 기기는 사설 IP 를 갖는다. 기기가 요청할 것이 생기면, 라우터의 고유한 포트를 사용해서 사설 IP 에서 공인 IP 로 변환한다(translation). 어떤 라우터는 접근할 수 있는 노드를 제한 할 수 있다.
> 

`ICE 프레임워크`가 등장한다. 이는 기기를 발견하고 연결하기 위한 프레임워크이다.

1. ICE는 UDP 를 통해 기기들을 서로 직접 연결 시도한다.
    1. ✅ 연결이 되었습니다. 이제 미디어를 교환합시다.
    2. ❌ 연결에 실패하였습니다. NAT 혹은 방화벽이 원인일 수 있습니다.
    
2. 기기가 NAT 뒤에 있다. STUN 서버가 이를 해결해 줄 수 있다.
    - `STUN` (Session Traversal Utilities for NAT) 는 기기의 공인 IP 를 알려준다. 기기의 NAT가 직접 연결을 허용하는지, 아닌지 파악하는 역할도 한다.
    - 클라이언트는 STUN 서버에 요청을 보낸다. STUN 서버는 클라이언트의 공인 주소와, 클라이언트가 NAT 뒤에서 접근이 되는지 알려준다.
    - 그 이후에 직접 다른 기기와 통신한다.
        1. ✅ 연결이 되었습니다. 이제 미디어를 교환합시다.
        2. ❌ 연결에 실패하였습니다. `TURN` 서버가 나설 때 입니다.

어떤 라우터는 `Symmetric NAT` 를 적용한다.

**Symmetric NAT** : 목적지에 따라서 같은 private IP 의 노드를 다른 공인 IP 와 포트로 매핑해준다. 이런 경우 라우터는 이전에 연결했던 기기에서의 연결만 허용한다.

- `TURN` ( Traversal Using Relays around NAT) 는 Symmetric NAT 의 제약조건을 우회하기 위해서 만들어졌다. TURN 서버와 연결을 맺고, 이 서버가 모든 교환 과정을 중개해준다. 모든 기기는 TURN 서버로 패킷을 보내고, 서버가 이를 포워딩한다. 당연히, 오버헤드가 있고 =) 다른 대안이 없을 때만 사용한다.

<br>

# STUN 과 TURN


WebRTC는 P2P 로 디자인 되어 있다. 그래서 유저들은 가능한 최대한 많은 직접적인 경로에 연결이 가능하다. 실제 사용환경에선 직접 연결이 실패했을 때의 대비책이 필요한다. 

대비책의 한 과정으로, WebRTC는 `STUN` 서버를 사용해 컴터의 IP를 가져오고 `TURN` 서버는 p2p 통신이 실패할 경우 릴레이서버로 동작함.

### 본격적인 WebRTC 부분

RTCPeerConnection 은 당사자들 간 데이터를 안정적이고 효율적으로 통신하게 해주는 요소다. 다음 목록은, 원래라면 개발자가 처리해야 부분이다.

- 패킷 로스를 가려줌
- 에코 캔슬링 (echo cancellation, 에코를 제거해서 통화 음질을 향상시키는 방법)
- 대역폭 조절
- dynamic jitter buffering
- automatic gain control (음량 조절 etc)
- 노이즈 제거와 압축
- 이미지 클리닝

<img src="https://github.com/user-attachments/assets/63e9dcfc-b50b-4927-a09c-6bcd610c0d77" width="70%"/>

<br>

# 다자 간 통신

WebRTC는 기본적으로는 P2P, 두 단말이 서로 1:1 통신을 하게 되어있다. 따라서 대규모 방송 서비스를 구축하거나 컨텐츠 가공이 필요할 경우 중앙 `미디어 서버`를 구축할 필요성이 생긴다. 이런 목적에 따라 SFU, MCU 아키텍처를 고려해볼 수 있다.

### P2P

중앙 미디어 서버 없이 종단 간 직접 연결하므로, 비용 측면에서 이득이 있다. 다만 peer 수가 증가할수록 개별 기기의 높은 성능을 요구한다. 1:1, 최소한 소규모 미디어 교환에 적합하다.

### MCU (Multipoint Control Unit)

한쪽 Peer에 서버를 두고, 들어오는 트래픽을 서버에서 믹싱해서 다시 내보내는 방식이다. 클라이언트와 네트워크의 부담이 줄어드는 반면, 중앙서버의 컴퓨팅 파워가 많이 요구된다. 여러 토픽에서는 낡은 기술이고 서버 운용 비용이 높아, WebRTC와 같은 실시간성 보장이 우선인 서비스인 경우 장점이 상쇄된다고 언급되어있다.

### SFU (Selective Forwarding Unit)

믹싱하지않고 트래픽을 선별적으로 배분해서 보내주는 방식. 각 peer 연결 할당과 encrypt / decrypt 역할을 서버가 담당한다. 1:N 스트리밍 구조에 적합하다고 한다.


<img src="https://github.com/user-attachments/assets/6774b36c-4ff5-4d1f-bed1-fe50ea6dcc83" width="70%"/>

<br>

# Kurento 라이브러리

‘EFFI’ 프로젝트에서는 다대다 실시간 통신 구현을 목표로 했었기 때문에 SFU 방식을 채택하였다. 

`Kurento Media Server` (이하 KMS)를 사용하게 되면, 브로드캐스팅을 위한 미디어 서버 구축을 스킵하고, 유저들간의 커넥션을 위한 signaling server만을 구축하면 되어서 구현이 쉬워진다.

Kurento 공식문서: https://doc-kurento.readthedocs.io/en/latest/


<br>

# 코드 설명

아래는 KMS 를 사용해 SFU 방식으로 구현한 실시간 화상통신 기능의 클라이언트 측 코드이다.

### 관련 state 설정 및 초기화

---

식별에 필요한 유저, 그룹, 미팅룸 Id를 추출하고, video, audio on/off 관리를 위한 state와 참여자 수를 count 하는 state 등을 설정하는 부분이다. 

참여자가 들어올 때마다 `participants` 객체에 추가된다.

```jsx
const KurentoCameras = ({ roomId, startDate, endDate }: TKurentoCamerasProps) => {
  const navigate = useNavigate();

  // 참여자가 1명 남았을 시 사용되는 토스트 알림 상태와 관련된 훅
  const { isToastOpen, handleToastChange, isToastAnimClose, handleToastClose } = useForceQuitToast();

  // 비디오 및 오디오가 활성화 여부 state
  const [isVideo, setIsVideo] = useState(true);
  const [isAudio, setIsAudio] = useState(true);
  
  // 참여자 수를 counting 하기 위한 state
  const [cameraCount, setCameraCount] = useState(0);
  
  // WebSocket과 하트비트 인터벌을 위한 useRef 훅
  const ws = useRef(null);
  const heartbeatInterval = useRef(null);
  const participants = useRef({});

  // 유저정보, 그룹정보 react-query에서 groupId, userId, memberList를 추출해 사용한다.
  const userInfo = useQueryClient().getQueryData<TUserInfoRes>([QUERY_KEY.userInfo]);
  const groupInfo = useQueryClient().getQueryData<TGroupMemberFetchRes>([
    QUERY_KEY.groupInfo,
    useGroupStore((state) => state.groupId),
  ]);
  const groupId = useGroupStore((state) => state.groupId);
  const userId = userInfo?.id;
  const memberList = groupInfo?.memberList;

  // webRTC 관련 로직들
  ...
  

  window.onbeforeunload = function () {
    leaveRoom();
  };
  
  
  return (
    <>
      <S.RoomCameraContainer>
        <div className="participants" data-count={cameraCount}>
	         // 유저 입장 시 이곳에 각 참여자(participant)의 video가 append 된다.
        </div>
      </S.RoomCameraContainer>

      <S.RoomButtonContainer className="room-button-container">
        // 카메라 on/off 버튼
        <S.RoomButton onClick={handleVideoButtonClick} $isActive={isVideo}>
          <S.Img src={isVideo ? ROOM_BUTTONS[0].changedImg : ROOM_BUTTONS[0].initialImg} />
        </S.RoomButton>
        
        // 오디오 on/off 버튼
        <S.RoomButton onClick={localAudioToggle} $isActive={isAudio}>
          <S.Img src={isAudio ? ROOM_BUTTONS[1].changedImg : ROOM_BUTTONS[1].initialImg} />
        </S.RoomButton>
        
        // 미팅룸 퇴장 버튼
        <S.LeaveRoomButton onClick={leaveRoom}>
          <S.Img src={ROOM_BUTTONS[2].initialImg} />
        </S.LeaveRoomButton>
      </S.RoomButtonContainer>
    </>
  );
};

export default KurentoCameras;
```

<br>

### WebSocket 연결 설정 및 서버측에서 받은 메세지 처리

---

WebSocket을 통해 서버와 메시지를 주고받으며 어떠한 실시간 화상 통신 관련 로직을 수행할지 처리한다.

```jsx
useEffect(() => {
    // WebSocket 연결 설정
    ws.current = new WebSocket('https://...');
    
    // WebSocket이 열렸을 때 실행되는 함수
    ws.current.onopen = function () {
    
      // 30초마다 ping메시지를 보내는 하트비트 인터벌 설정
      heartbeatInterval.current = setInterval(() => {
        if (ws.current.readyState === WebSocket.OPEN) {
          const message = {
            id: 'ping',
          };
          sendMessage(message);
        }
      }, 30000);
      
      // 연결 메시지 전송
      const message = {
        id: 'connect',
        userId: userId,
        roomId: roomId,
      };
      sendMessage(message);
    };
    
    // WebSocket이 닫혔을 때 실행되는 함수
    ws.current.onclose = function () {
      clearInterval(heartbeatInterval.current);
    };
    
    // 서버 측에서 보낸 메시지를 수신했을 때 실행되는 함수
    // 받은 메시지를 파싱해서 switch문을 사용해 메시지 유형에 따라 처리한다.
    ws.current.onmessage = function (message) {
      const parsedMessage = JSON.parse(message.data);
      switch (parsedMessage.id) {
        case 'existingPeers':
          // 기존 참가자 처리
          onExistingParticipants(parsedMessage);
          break;
        case 'newPeerArrived':
          // 새로운 참가자 처리
          onNewParticipant(parsedMessage);
          break;
        case 'receiveVideoAnswer':
          // 비디오 응답 처리
          receiveVideoResponse(parsedMessage);
          break;
        case 'iceCandidate':
          // ICE 후보 추가
          participants.current[parsedMessage.userId].rtcPeer.addIceCandidate(parsedMessage.candidate, function (error) {
            if (error) {
              console.error('Error adding candidate: ' + error);
              return;
            }
          });
          break;
        case 'peerDisconnect':
          // 참가자 미팅룸에서 떠남 처리
          onParticipantLeft(parsedMessage);
          break;
        case 'onHandleDevice':
          // 참가자의 video,audio on/off 상태를 다른 유저들에게 알림 처리
          onHandleDevice(parsedMessage);
          break;
        case 'pong':
          // 하트비트를 위한 메시지로 서버에서 메시지를 보내주기만 할 뿐 아무런 동작도 하지 않는다.
          break;
        default:
          console.error('적절하지 않은 메시지 형식입니다 : ', parsedMessage);
      }
    };
    return () => {
      if (ws.current) {
        ws.current.close();
      }
      clearInterval(heartbeatInterval.current);
    };
}, []);
```

메시지는 아래 함수를 통해 전송한다.

```jsx
  function sendMessage(message) {
    const jsonMessage = JSON.stringify(message);
    if (ws.current && ws.current.readyState === WebSocket.OPEN) {
      ws.current.send(jsonMessage);
    }
  }
```

<br>

### onNewParticipant

---

새로운 참가자가 방에 입장 시 호출된다. 참가자의 `userId` 를 인자로 받아 해당 참가자의 video stream을 수신한다. 

```jsx
  const onNewParticipant = (request) => {
    receiveVideo(parseInt(request.userId));
  };
```

<br>

### receiveVideoResponse

---

WebRTC 연결 과정에서 비디오 응답을 처리한다. `result.sender` 는 응답을 보낸 참가자의 Id이다.  이를 사용해 특정 참가자를 식별하고, `sdpAnswer` 를 받아와서 해당 참가자의 RTCpeer 객체에 이를 적용해 webRTC 연결을 설정한다.

```jsx
  const receiveVideoResponse = (result) => {
    participants.current[result.sender].rtcPeer.processAnswer(result.sdpAnswer, function (error) {
      if (error) return console.error(error);
    });
  };
```

<br>

### onExistingParticipants

---

방에 입장 시 이미 방에 참가하고 있는 다른 참가자들의 video stream을 설정하고, 현재 사용자의 video stream을 송출할 수 있도록 WebRTC peer 연결을 설정한다. 

```jsx
  async function onExistingParticipants(msg) {
    // 미디어 스트림 제약 조건 설정
    const constraints = {
      video: {
        width: 1280, // 해상도
        frameRate: 40, // 프레임
      },
      audio: {
        autoGainControl: true,
        channelCount: 2,
        echoCancellation: true,
        latency: 0,
        noiseSuppression: true,
        sampleRate: 48000,
        sampleSize: 16,
        volume: 0.5,
      },
    };

    // 현재 사용자 정보로 새로운 참가자 객체 생성
    const participant = new Participant(userId, userInfo, sendMessage);
    participants.current[userId] = participant;
    
    // 참가자의 video 요소 가져오기
    const video = participant.getVideoElement();
    
    // ICE 서버 정보 가져오기
    // 보안을 위해 jwt token을 사용해 호출한다.
    const { turnIpAddress, turnPort, turnServerId, turnServerPassword } = await getIceServers();

    // 새로운 ICE 서버 정보 설정
    const newIceServersInfo = [
      {
        urls: `turn:${turnIpAddress}:${turnPort}?transport=tcp`,
        username: turnServerId,
        credential: turnServerPassword,
      },
    ];
    
    // WebRTC 피어 옵션 설정
    const options = {
      localVideo: video,
      mediaConstraints: constraints,
      onicecandidate: participant.onIceCandidate.bind(participant),
      configuration: {
        iceServers: newIceServersInfo,
      },
    };
    
    // WebRTC 피어 생성 및 설정
    participant.rtcPeer = new kurentoUtils.WebRtcPeer.WebRtcPeerSendonly(options, function (error) {
      if (error) {
        return console.error(error);
      }
      this.generateOffer(participant.offerToReceiveVideo.bind(participant));
    });
   
    // 기존 참가자들의 video stream 수신
    msg.userIdList.forEach((item) => {
      receiveVideo(item);
    });

    // 카메라(참여자) 업데이트
    setCameraCount(Object.keys(participants.current).length);
  }

```

<br>

### leaveRoom

---

현재 사용자가 방을 떠날 때를 처리한다. ‘EFFI’ 에서는 참가자가 1명 남았을 시 5분뒤 회의가 자동 종료되고, 회의 종료 시 회의 리포트가 생성되는데 리포트에는 회의 진행시간 및 예상 진행시간 보다 얼마나 초과되었는지에 관한 정보가 들어간다. 

이를 위해 방을 떠날 시 회의 종료 시간을 업데이트 해주고, 서버에 ‘disconnect’ 메시지와 `userId` 를 보내 어떤 인원이 나갔는지 알려준다. (이에 대한 응답으로 서버에서는 ‘peerDisconnect’메시지를 보내고 클라이언트는 onParticipantLeft 함수를 호출한다.) 이후 그룹 홈으로 리다이렉트 시킨다.

```jsx
  async function leaveRoom() {
    if (cameraCount === 1 && isDurationOver) {
      const currentDateTime = new Date();
      currentDateTime.setHours(currentDateTime.getHours() + 9);
      const isoDateTime = currentDateTime.toISOString();
      await meetingEndDateMutation.mutateAsync(isoDateTime);
    }
    sendMessage({
      id: 'disconnect',
      userId: userId,
    });
    localStorage.setItem('isFromMeeting', 'true');
    navigate('/group-home');
  }
```

<br>

### onParticipantLeft

---

클라이언트에서 보낸 ‘disconnect’ 메세지에 대한 응답으로 서버에서는 ‘peerDisconnect’ 메시지로 보내고, 이를 통해 해당 함수를 호출한다. 

```jsx
  function onParticipantLeft(request) {
    // 참가자 ID를 사용하여 participants에서 해당 참가자를 가져옴
    const participant = participants.current[request.userId];
    
    // 참가자의 rtcPeer 해제, participants div컨테이너에서 참가자를 삭제
    participant.dispose();
    
    // participants 객체에서 삭제
    delete participants.current[request.userId];
    
    // 참여자 수 업데이트
    setCameraCount(Object.keys(participants.current).length);
    playSound('leaveRoom');
  }
```

<br>

### receiveVideo

---

WebRTC를 사용하여 다른 참가자의 video stream을 수신 및 처리하는 역할을 한다. 이 함수는 새로운 참가자가 방에 들어올 때마다 호출되고, WebRTC peer를 설정하고 해당 참가자의 비디오를 화면에 보여준다.

새 참가자에 대한 객체를 생성하고, ICE 서버 정보를 가져와 WebRTC 옵션을 설정한다. 옵션과`kurentoUtils.WebRtcPeer.WebRtcPeerRecvonly`를 사용하여 WebRTC 피어를 설정하고,  원격 video stream을 수신한다. `generateOffer` 메서드를 호출하여 연결 요청(offer)을 생성하고 `offerToReceiveVideo` 메서드를 바인딩하여 비디오 수신을 준비한다.

```jsx
  async function receiveVideo(sender) {
    // sender ID를 사용하여 참가자 정보를 가져옴
    const senderInfo = memberList?.find((item) => item.id === sender);

    // 새로운 Participant 객체 생성
    const participant = new Participant(sender, senderInfo, sendMessage);
    participants.current[sender] = participant;
    
    // 참가자의 video 요소를 가져옴
    const video = participant.getVideoElement();
    
    // ICE 서버 정보를 가져옴
    const { turnIpAddress, turnPort, turnServerId, turnServerPassword } = await getIceServers();
    const newIceServersInfo = [
      {
        urls: `turn:${turnIpAddress}:${turnPort}?transport=tcp`,
        username: turnServerId,
        credential: turnServerPassword,
      },
    ];
    
    // WebRTC 옵션 설정
    const options = {
      remoteVideo: video,
      onicecandidate: participant.onIceCandidate.bind(participant),
      configuration: {
        iceServers: newIceServersInfo,
      },
    };
     
    // WebRtcPeer 객체 생성 및 Offer 생성
    participant.rtcPeer = new kurentoUtils.WebRtcPeer.WebRtcPeerRecvonly(options, function (error) {
      if (error) {
        return console.error(error);
      }
      this.generateOffer(participant.offerToReceiveVideo.bind(participant));
    });
    
    // 현재 참가자 수 업데이트
    setCameraCount(Object.keys(participants.current).length);
  }
```

<br>

# 프로젝트의 전체적인 실시간 화상통신 flow

1. **비디오 스트림 수신 설정**:
    - `receiveVideo` 함수를 통해 새로운 참가자의 비디오 스트림을 수신하기 위해 WebRTC 피어를 설정
    - ICE 서버를 구성하여 TURN 서버를 설정
    - WebRTC 피어를 `WebRtcPeerRecvonly`로 설정하고, 비디오 스트림을 받을 준비를 한다.
2. **참가자 관리**:
    - 참가자가 방에 들어오면 video stream을 설정
    - 참가자가 방을 떠나면 해당 참가자의 비디오 스트림을 종료하고, 참가자 목록에서 제거
3. **회의 종료 처리**:
    - 사용자가 방을 떠날 때 `leaveRoom` 함수가 호출됨
    - 만약 방에 남아있는 참가자가 1명이고 회의 시간이 초과되었다면, 회의 종료 시간을 서버에 기록
    - 서버에 `disconnect` 메시지를 보내 연결을 종료
    - 사용자를 ‘그룹 홈’ 페이지로 리다이렉트
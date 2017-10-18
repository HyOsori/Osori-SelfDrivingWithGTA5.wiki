1강에서는 OpenCV를 이용해 GTA5의 화면 Frame을 읽어오는 간단한 강의이다.

# Source Code
```python3
np.array(ImageGrab.grab(bbox=(0, 25, 800, 615))) # (0, 25) 지점에서 너비 800pixel, 높이 615pixel
```
* 왼쪽 윗 모서리를 (0, 0)이라고 하였을 때 (x, y) 위치로 부터 (x + width, y + height) 만큼의 Frame을 읽어온다.

```python3
cv2.imshow('window', cv2.cvtColor(printscreen, cv2.COLOR_BGR2RGB))
```
* ImageGrab을 통해 화면을 읽어 오는 경우, Pixel 값들이 BGR 포맷으로 읽어지게 된다,<br>
BGR로 읽혀진 값을 RGB로 변환해주어야 똑같은 화면으로 보여지게 된다.<br>

_왜 BGR로 값이 읽어지게 되는지 아시는 분은 Issue로 알려주시면 감사드리겠습니다.<br>_

# 전체 Source Code
```python3
import numpy as np
from PIL import ImageGrab
import cv2
import time

# 800x600 windowed mode

def screen_record(): 
    last_time = time.time()

    while(True):
        printscreen =  np.array(ImageGrab.grab(bbox=(0, 25, 800, 615)))
        print('loop took {} seconds'.format(time.time()-last_time))  # frame 측정을 위한 로그
        last_time = time.time()
        cv2.imshow('window',cv2.cvtColor(printscreen, cv2.COLOR_BGR2RGB))
        if cv2.waitKey(25) & 0xFF == ord('q'):
            cv2.destroyAllWindows()
            break
```

## 팀장(Sentdex)님이 진단한 현재 문제점
현재 GTA5라는 프로그램은 GPU를 통해 렌더링되지만 위의 방식으로 화면에서 Frame을 읽어드리는 것은<br>
CPU로 이뤄지기 때문에 끊겨보임(10fps ~ 13fps), 그러나 Image Processing을 하는데에는 무리 없음<br>
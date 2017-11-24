```python
import numpy as np
from PIL import ImageGrab
import cv2
import time
from directkeys import ReleaseKey, PressKey, W, A, S, D 

# 이미지 처리
def process_img(original_image):
    processed_img = cv2.cvtColor(original_image, cv2.COLOR_BGR2GRAY)

    # OpenCV에서 제공하는 Canny Edge Detection 알고리즘을 적용해 프레임에서 외곽선들만 추출
    processed_img = cv2.Canny(processed_img, threshold1=200, threshold2=300)

    # 화면에서 관심영역(Region Of Interests)을 점들의 2차원 좌표로 표현
    vertices = np.array([[10,500],[10,300],[300,200],[500,200],[800,300],[800,500],], np.int32)
    processed_img = roi(processed_img, [vertices])
    
    return processed_img

# 이미지에서 2차원 좌표 배열로 입력된 관심영역(Region Of Interests)의 선분들만 남기고, 나머지 픽셀들을 제거
def roi(img, vertices):
    #blank mask:
    mask = np.zeros_like(img)
    # fill the mask
    cv2.fillPoly(mask, vertices, 255)
    # now only show the area that is the mask
    masked = cv2.bitwise_and(img, mask)
    return masked

def main():
    last_time = time.time()
    while(True):
        screen =  np.array(ImageGrab.grab(bbox=(0,40, 800, 640)))
        new_screen = process_img(screen)
        print('Loop took {} seconds'.format(time.time()-last_time))
        last_time = time.time()
        cv2.imshow('window', new_screen)
        #cv2.imshow('window2', cv2.cvtColor(screen, cv2.COLOR_BGR2RGB))
        if cv2.waitKey(25) & 0xFF == ord('q'):
            cv2.destroyAllWindows()
            break
```

# 관심영역 Idea 그림 요약
![idea-of-roi](https://github.com/HyOsori/Osori-SelfDrivingWithGTA5/blob/master/resources/imgs/idea-of-roi.png?raw=true)

# ROI 적용 후 이미지
![roi-and-edge](https://github.com/HyOsori/Osori-SelfDrivingWithGTA5/blob/master/resources/imgs/roi-and-edge.jpg?raw=true)
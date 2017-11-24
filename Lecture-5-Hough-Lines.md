```python
import numpy as np
from PIL import ImageGrab
import cv2
import time
from directkeys import ReleaseKey, PressKey, W, A, S, D 

# 입력으로 들어온 img에 선들을 흰색으로 추가
def draw_lines(img, lines):
    for line in lines:
        coords = line[0]
        cv2.line(img, (coords[0], coords[1]), (coords[2], coords[3]), [255,255,255], 3)

# 이미지 처리
def process_img(original_image):

    processed_img = cv2.cvtColor(original_image, cv2.COLOR_BGR2GRAY)
    processed_img = cv2.Canny(processed_img, threshold1=200, threshold2=300)

    vertices = np.array([[10,500],[10,300],[300,200],[500,200],[800,300],[800,500],], np.int32)

    # 이미지 정규화
    processed_img = cv2.GaussianBlur(processed_img,(5,5),0)

    # 관심영역 필터링
    processed_img = roi(processed_img, [vertices])

    # HoughLinesP API
    # http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_imgproc/py_houghlines/py_houghlines.html

    # 허프 알고리즘을 이용한 직선 검출
    #                       edges          rho theta      thresh min length max gap
    lines = cv2.HoughLinesP(processed_img, 1,  np.pi/180, 180,   20,        15)
    
    # 검출된 직선 그리기
    draw_lines(processed_img, lines)
    
    return processed_img

# 4강 참고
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

# 결과물 예시
![blurred-and-lines-detected](https://github.com/HyOsori/Osori-SelfDrivingWithGTA5/blob/master/resources/imgs/blurred-and-lines-detected.jpg?raw=true)
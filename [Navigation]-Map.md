# 사전 준비
- map SLAM
- Save map
# Map Files
```
maze_map.pgm  
maze_map.yaml
```
- 두가지 파일로 구성되어있다.
- 사진, yaml 파일
## Param
```
image: maze_map.pgm
resolution: 0.010000
origin: [-5.000000, -5.000000, 0.000000]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
```
1. image
- Occupancy data를 포함한 이미지 파일 경로
  - yaml파일에 대한 절대 또는 상대경로가 될 수 있다. (둘다 된다는 의미인듯)
2. resolution
- map의 해상도이다.
- meters / pixel
3. origin
- map에서 좌하단 픽셀에 대한 2D pose이다. (x, y, yaw)
  - yaw는 반시계방향 rotation을 의미하고, 0은 no rotation을 의미한다.
4. negate
- Free영역(White)인지, Ocuupied(Black)의 Semantics를 반전해준다.
5. occupied_thresh
- 이 threshold 이상인 Occupancy probability를 가진 Pixel은 완전히 Occupied로 취급한다.
6. free_thresh
- 이 threshold 이하인 Occupancy probability를 가진 Pixel은 완전히 Free로 최급한다.
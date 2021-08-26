# What is the Path Planning
- 모바일 로봇의 Path Planning이라는 것은 장애물을 피하면서 시작점에서 목적지까지 이동하기위해 **로봇이 취할 기동순서를 결정**하는 것이다.
- 다익스트라, A_star, D_star, Artificial potential field method, Visibility graph method 등이 있다.
- Path Planning 알고리즘들은 Occupancy grid 또는 Graph 기반이다.
## Graph Methods
- 로봇이 존재할 수 있는 장소와 이 장소들 간에 이동할 수 있는 확률들을 정의한다.
- representation graph 에서는 꼭짓점(vertices)은 건물 내 장소를 정의하고 Edge들은 다른 장소 사이의 경로로 정의한다.
- 각 Edge는 이동하는 경로에 대한 어려움을 표현하는 Weight를 할당되어있다.
  - 예를들어 문을 여는데 필요한 에너지, 문의 넓이 등
- 궤적(trajectory)를 찾는 것은 두 꼭짓점 사이 가장 짧은 경로 를 찾는 것을 기반으로 한다.
  - 하나는 robot의 현재 position, 다른 하나는 목적지의 position이 될 것이다.
## Occupancy grid methods
- Occupacny grid는 map pixels 과 같이 world를 cell로 나누고 그것들은 occupied냐 free냐로 할당한다.
- cell들중 하나는 로봇의 Position으로, 또다른 cell은 목적지가 될 수 있다.
- 궤적을 찾는 것은 Occupied cell에 겹치지 않는 가장 짧은 Line을 찾는 것을 기반으로 한다.

# Move Base
- ROS에서는 Path Planner로써 move_base package의 move_base Node가 있다.
- **Robot은 cmd_vel topic을 Subscribe 한다.**
  - geometry_msgs/Twist type 메시지다.
- **Starting point 에 대한 로봇의 상대위치와 로봇에 대한 laser scanner의 상대위치 사이 transform topic을 Publish해야한다.**
- **map topic을 Publish 해야한다.**
  - nav_msgs/OccupancyGrid type의 메시지다.
## move_base node configuration
- Move_base Node는 occupancy grid 기반으로 cost map을 만든다.
- cost map은 모둔 Cell 들이 cost value가 할당되어있다.
  - 이 Cost value는 장애물과의 거리를 결정한다.
  - value가 높을 수록 더 가까운 거리에 있음을 의미한다.
- 이러한 Map으로 가장 적은 Cost를 가진 셀들을 지나는 궤적이 만들어진다.
- Move_base 노드는 두가지 cost 맵을 사용한다.
  - 1. 현재 모션을 결정하는 local
  - 2. 더 넓은 범위의 궤적을 위한 global
- cost map과 trajectory planner에 대한 어떤 파라미터들을 정의할 필요가 있다.
  - 이는 yaml 파일로 구성된다.

## 1. Common parameters for cost map
- Common 파라미터들은 local, global costmap에 사용된다.
```yaml
obstacle_range: 6.0
```
- 이 범위에 있는 장애물들은 Path Planning 동안 고려된다.
```yaml
raytrace_range: 8.5
```
- free 영역에서 고려되는 범위를 정의한다.
```yaml
footprint: [[0.12, 0.14], [0.12, -0.14], [-0.12, -0.14], [-0.12, 0.14]]
```
- robot outline에 대한 좌표를 정의한다.
- 이는 충돌체 Detecting하는 동안 고려된다.
```yaml
map_topic: /map
```
- Occupancy grid가 Publish 되는 토픽을 정의한다.
```yaml
subscribe_to_updates: true
```
- move_base가 map이 업데이트 되었는지 주기적으로 확인해야하는지를 정의한다.
```yaml
observation_sources: laser_scan_sensor
```
- data를 제공하는 데에 사용되는 센서의 타입을 정의한다.
```yaml
laser_scan_sensor: {sensor_frame: laser, data_type: LaserScan, topic: scan, marking: true, clearing: true, min_obstacle_height: 0.0, max_obstacle_height: 5.0, obstacle_range: 6.0, raytrace_range: 8.5}
```
- 이 파라미터는 사용되는 sensor에 대한 속성들을 정의한다.
```
sensor_frame : 센서에 묶여있는 좌표 프레임
data_type : 센서에 의해 publish된 메시지 Type
topic : 센서 데이터가 Publish 되는 topic 이름
marking : 센서가 Occupied 영역을 표시하는데 사용되면 true
clearing : 센서가 clear 영역을 표시하는데 사용되면 true
min_obstacle_height : 타당하다고 고려되어지는 sensor 판독에 대한 최소 미터단위 높이
max_obstacle_height : 타당하다고 고려되어지는 sensor 판독에 대한 최대 미터단위 높이
obstacle_range : sensor data를 사용해서 장애물이 Cost map에 포함되어질 최대 범위 미터
raytrace_range : 
```
```yaml
global_frame: map
```
- 이 파라미터는 occupancy grid map에 묶여있는 좌표 frame 정의한다.
```yaml
robot_base_frame: base_link
```
- 로봇에 묶여있는 좌표 frame을 정의한다.
```yaml
always_send_full_costmap: true
```
- costmap이 항상 완성된 data로 publish 되야하는 지를 결정하는 파라미터
```yaml
plugins:
- {name: inflation_layer,        type: "costmap_2d::InflationLayer"}
- {name: obstacle_layer,         type: "costmap_2d::ObstacleLayer"}
```
- plugin을 지정할 수 있는데, 이건 뭔지 잘 모르겠다.
```yaml
static_layer:
    map_topic: /map
    subscribe_to_updates: true
obstacle_layer:
    observation_sources: laser_scan_sensor
    laser_scan_sensor: {sensor_frame: laser, data_type: LaserScan, topic: scan, marking: true, clearing: true, min_obstacle_height: 0.0, max_obstacle_height: 5.0, obstacle_range: 6.0, raytrace_range: 8.5}
```
- 특정 layer가 어떻게 보이는지를 명시한다.
```yaml
obstacle_range: 6.0
raytrace_range: 8.5
footprint: [[0.12, 0.14], [0.12, -0.14], [-0.12, -0.14], [-0.12, 0.14]]
map_topic: /map
subscribe_to_updates: true
global_frame: map
robot_base_frame: base_link
always_send_full_costmap: true
static_layer:
    map_topic: /map
    subscribe_to_updates: true
plugins:
    - {name: inflation_layer,        type: "costmap_2d::InflationLayer"}
    - {name: obstacle_layer,         type: "costmap_2d::ObstacleLayer"}
obstacle_layer:
    observation_sources: laser_scan_sensor
    laser_scan_sensor: {sensor_frame: laser, data_type: LaserScan, topic: scan, marking: true, clearing: true, min_obstacle_height: 0.0, max_obstacle_height: 5.0, obstacle_range: 6.0, raytrace_range: 8.5}
```
- costmap_common_params.yaml 예시

## 2. Local cost map 에 대한 Paramaeters
```yaml
update_frequency: 5
```
- 얼마나 cost를 다시 계산할지를 정의한다.
```yaml
update_frequency: 5
```
```yaml
update_frequency: 5
```
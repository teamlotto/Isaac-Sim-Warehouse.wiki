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

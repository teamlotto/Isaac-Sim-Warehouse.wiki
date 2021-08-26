# What is AMCL ?
- 2D 상에서 로봇을 움직임에 대한 확률적 위치 시스템(Probabilistic localization system)이다.
- Adaptive Monte Carlo localization 접근을 수행한다.
- map에 대해서 robot의 pose를 추적하기위해서 특정 filter를 사용하고 있다.
- [described by Dieter Fox](https://papers.nips.cc/paper/2001/file/c5b2cebf15b205503560c4e8e6d1ea78-Paper.pdf)
- 기본적으로 **map이 어떻게 보이느냐 + 현재의 laser scan이 어떻게 map에 match되냐**에 따라 로봇을 map에 위치시켜준다.
- **AMCL + map_server가 Gmapping을 대체한다.**

# Paramas
## 1. scan
- Laser scan topic
## 2. global_frame_id
- global frame에 대한 Frame name 이다. 보통 map 이다.
## 3. odom_frame_id
- odom의 Frame name
## 4. base_frame_id
- base의 Frame name
## 5. odom_model_type
- Navigation하는 방법에대한 Option이다.
- diff, omni 보통 -corrected sucffix를 가진 알고리즘으로 고정한다. (ex) diff-corrected
## 6. update_min_d
- filter update 수행하기 전 병진 움직임 (Translation Movement)이다.
## 7. update_min_a
- filter update 수행하기 전 회전 움직임 (Rotational Movement)이다.
## 8. min_particles
- 얼마나 많은 laser scan point를  사용할지이다. 이 point를 통해 position을 추정하는데 사용한다.
## 9. tf_broadcast
- global frame과 odomery frame 사이 transform을 Publish하게 되면 실행된다.
## 10. initial_pose_x
- initial pose 평균 x다.
- robot이 navigation을 시작하는 장소가 map에 대한 start point랑 다르면 0과 다른 param을 지정해줘야한다.
## 11. initial_pose_y
- initial pose 평균 y
## 12. initial_pose_a
- initial pose 평균 yaw

# Initial Pose
- initial_pose_* 를 사용하면 map origin이 어디인지를 확실하게 해준다. 그러면 이 지점에서 로봇의 상태 좌표를 지정해준다.
- distance : meters
- angle : radians
- AMCL에 의해 계산된 pose가 맞지 않으면 rviz에서 2D Estimate Pose사용을 사용해준다.
- navigation goal과 같은 방법으로 Point를 선택하면된다.
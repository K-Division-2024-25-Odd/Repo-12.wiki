### Weights assigned to prioritized Objectives:

List of objectives :
1) Safety
2) Ease of use
3) Portability
4) Use of standard parts
5) Cost

Weightages assigned:
| Objectives |weights|
|---|---|
| Safety| 9 | 
| Ease of use| 7 |
| Portability | 5 |
| use of Standard parts| 6 | 
| Cost | 6 |

Pugh chart :
| Design objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5|
|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
|  safety | 9 | + | datum | - | 0 | + | 
|  Ease of use | 7 | 0 | datum | - | - | - |
|  Portability | 5 | - | datum | + | - | - |
|  Use of standard parts| 6 | ++ | datum | + | + | - |
|    Cost   | 6 | 0 |  datum | - | - | + | 
|  score(+) |   | 21 | 0     | 11 | 6 | 15 |
|  score(-) |   | 5 |  0     | 22 | 18 | 18 |
| Total |    | 16 | 0 | -11 | -12 | -3 |


### Explanation of mechanism :
1) Design idea 1: This model features a simple layout with rubberized fingers mounted onto a palm structure each finger includes small servo motors placed at finger joints, allowing bending and gripping movements the motors are linked to rubberized sections the palm base houses the actuaters and connects to the control unit. sensors are positioned at the finger tips 

2) Design idea 2 : each finger joint is controlled by individual servo motors, precisely aligned within the finger structure. A control module equipped with machine learning processor is embedded within the palm. the wrist section contains stabilization components  and connects to a compact battery unit 

3) Design idea 3 : uses electromagnet embedded in the finger tips and palms a central data processing unit is located in the palm and object sensors are embedded across the hand. The wrist area houses the weighted base, while the battery compartment include power saving circuitry 

4) Design idea 4 : Includes a simple mechanical actuator system for each finger, with actuator positioned in the palm area and directly connected to the fingers pressure sensors are present at each finger tip. the palm is designed to balance the weight of actuator.

5) design idea 5 : Integrates a network of flex sensors and pressure sensors along each finger. Small motors at each joints are placed the palm contains an IMU and stabilizing weights. The wrist area hosts a rechargeable battery and energy saving circuitry. A compact control module is embedded in the wrist.

* Why design idea 1 is preferred over the other design ideas?
* The basic hand assist model is more feasible due to its simplicity and lower cost. With fewer components and straightforward servo-driven rubberized fingers, it's easier to build, maintain, and operate compared to more complex models. This model provides reliable assistance for basic tasks without needing advanced sensors ,making it ideal for elderly users who need a dependable, user friendly solution for daily activities.

### Justification for scores provided:
| Design No | Objectives | Score | Justification for the score |
|-----------|------------|-------|-----------|
| 1  | safety |  +  |  3D printed materials |
|    | Ease of use | 0 | Similar to datum |
|    | Portability | - | Long size | 
|    | Use of standard parts| ++ | Standardized parts used for body and gripping |  
|    | Cost | 0 | Moderate |
|  2 | Safety | datum | nil |
|    | Ease of use | datum | nil |
|    | Portability | datum | nil |
|    | Use of standard parts| datum | nil |
|    | Cost | datum | nil |
|  3 | safety | - | Mechanical parts are riskier |  
|    | Ease of use | - | Mechanical parts need maintenance |
|    | Portability | + | Heavy but portable |
|    | Use of standard parts| + | Durable |
|    | Cost | - | Costly cause of standard products |
| 4  | safety | 0 | Similar to datum |
|    | Ease of use | - | Riskier than datum for complex parts |
|    | Portability | - | Long size |
|    | Use of standard parts| + | Standard products are used |
|    | Cost | - | Cost increase due to standard parts |
| 5  | Safety | + | Safer as there is no risk of tools |
|    | Ease of use | - | Not easier for strong grips |
|    | Portability | - | Long size |
|    | Use of standard parts| - | No use of standard products |
|    | Cost | + | Cheaper as there is no use of standard parts |

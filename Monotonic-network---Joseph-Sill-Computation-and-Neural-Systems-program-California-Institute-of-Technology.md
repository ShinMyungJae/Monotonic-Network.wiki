Monotonicity는 많은 분야에서 제약 조건으로서 요구 되고 있습니다. 
이 논문에서는 Machine learning model이 단조 함수와 유사하게 작동하도록 하는 방법을 제시 합니다.
증명을 통해서 Monotonic networks가 continuous, differentiable 단조 함수와 global approximation이 가능함을 보여줍니다. 
그리고, 이 monotonic network를 활용해서 real-world task 에 rating prediction을 수행하여 평가합니다. 

-----------------------------------------------------------------------------------------------
Monotone problem은 input의 증가와 함께 output의 증가가 요구되는 상황에서 발생합니다. 대표적으로
digital-to-analog converters (DACs) 문제로 이는 다양한 오디오와 비디오 분야에서 사용되는 기술입니다. digital signal input의
증가에 따라서 analog signal output이 함께 증가해줘야 하는 문제를 다루므로 converter의 monotonic function이 매우 중요합니다.
-----------------------------------------------------------------------------------------------

이미 많은 연구들이 neural network가 monotonicity를 갖도록 하는 연구들이 이루어 졌습니다. 대표적으로 "Monotonic network" 가 있으며,
"Monotone and Partially Monotone Neural network" Hennie Daniels [TONN2010] 과 같이 보다 심층적으로 연구를 수행한 논문들도 존재합니다.



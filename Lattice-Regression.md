# **[Abstract]**
 이 논문의 저자는 low-dimensional regression 을 수행함에 있어서 training sample들을 나타내는 function을 구해낼 때(근사시킬때) 효과적인 empirical risk minimization framework를 제안한다. empirical 실증적인이란 의미는 training sample들을 학습하는 과정에서 직접 function을 근사시키기 때문에 사용하였다고 생각하였다.

> 시스템의 특성을 이해하기 위해서는 수학적인 모델이 필요하다. 그리고 이 시스템 모델에 바탕을 두고 제어기를 설계한다. 예를 들면 전압- 전류식이 있다면 이 수식내에는 저항 등이 포함될 것이다. 이 저항값을 알아야 원하는 전압이나 전류를 제어할 수 있을 것이다.
수학적인 모델이란 시스템의 입력과 출력 사이의 관계를 나타내는 방정식이다. 또한 수학적 모델은 수식내의 파라메터 성격에 따라 parametric model과 non-parametric model로 나누어 생각할 수 있다. 

> parametric model은 수식내에 실제 파라메터가 포함되어 있는 경우이며, 예를 들면 전압, 전류 사이의 관계식에서의 저항값 등 실제 존재하는 값을 의미하는 파라메터가 포함되어 있 는 수식같은 것이 이에 해당된다.

> Non-parametric model은 임펄스 응답이나 주파수 스펙트럼 같은 의미없는 파라메터가 포함되어 있는 수식 모델을 말한다.

 대부분의 non-parametric regression technique들은 하드웨어에서의 효율적인 실행을 고려한 모델들을 만들어내지 않는다. 대표적으로 support vector regression, Gaussian process regression들이 있으며, 이는 regression 과정에서 kernel computation들이 요구된다. 그리고 K-NN 같은 기법에서도 실제 실행순간 nearest neighbors를 찾는 연산을 요구 한다.

# **[Introduction]**

domain이 알려져 있거나, bounded 되어있는 경우에서의 함수를 근사화 시킬 때, 효과적인 regression을 위한 접근법은 domain 내의 value들의 regular lattice를 저장하는 방법이다. 규칙적인 점의 배열을 격자(lattice)라고도 한다. lattice vertice들로부터 test sample을 interpolate (보간)을 수행한다. 

> http://darkpgmr.tistory.com/117 에서 1D Interpolation에 대한 기본적인 개념을 참조할 수 있다. 

> Interpolation(인터폴레이션, 보간)이란 알려진 지점의 값 사이(중간)에 위치한 값을 알려진 값으로부터 추정하는 것을 말한다.예를 들어, 어떤 사람이 20살일때 키와 40살에서의 키를 보고 30살에서의 키를 추측하는 것은 interpolation이라고 한다. 


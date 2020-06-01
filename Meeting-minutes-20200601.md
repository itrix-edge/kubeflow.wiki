Weekly work report:

Kubeflow Inference 

* Kubeflow 在Model Serving有提供幾種服務可以選(例如 TensorFlow Serving)，目前看起來應該會使用KFServing。
  * Kubeflow 0.7 主要新功能 KFServing
![](https://miro.medium.com/max/1400/0*7Golk6W36HfWWDtx)
* KFServing主要做model deploy的life cycle 
  *     - Serverless ML inference
        - Canary rollout
        - Model Explanations
        - optional Pre/Post processing

  	- KFS在kubeflow安裝後就包在裡面，本身也可以單獨在K8S上透過kubectl安裝使用
		https://raw.githubusercontent.com/kubeflow/kfserving/master/install/0.2.2/kfserving.yaml


* 先準備一套 applience 專門做 Kubeflow(KFS)測試，Kubeflow不一定是佈署在這裡，applience有可能只是被服務的，待實做後釐清架構。

* KFS是放在 EDGE端 還是Cloud端，目前看起來Training應該會放在cloud端。如果放在EDGE端，就要單獨安裝。


2. Change lab Kubernetes cluster from R10(Wistron) machine room to CDC(R530) machine room


Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)

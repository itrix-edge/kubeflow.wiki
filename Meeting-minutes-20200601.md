
Kubeflow Inference 

* Kubeflow在Model Serving有提供幾種服務可以選
  * TensorFlow Serving
  * TensorFlow Batch Prediction
  * Pytorch Serving
  * NVIDIA Triton inference Server (TensrortRT)
  * Seldon Core Service
  * BentoML


* 目前針對KFServing深入研究
  * Kubeflow 0.7 主要新功能 KFServing

  * Tensorflow Serving 只能支援 Tensorflow 產出的模型，KFServing 作為工具箱提供了通用的介面使KFServing盡力支援不同的 Framework。
  * Tensorflow Serving 直接透過 Docker 部署服務沒辦法維護服務的可用性與彈性。 KFServing 搭配 Kubernetes ，服務將以 pod/service 存在，即可直接交由 Kubernetes 來維護 pod 生命週期，並且可以做到auto-sacling應付流量，或是rolling update( 0-down-time)來更新模型。

![](https://miro.medium.com/max/1400/0*7Golk6W36HfWWDtx)

  * KFServing具有以下特點
      * Serverless ML inference
      * Canary rollout
      * Model Explanations
      * optional Pre/Post processing

* KFS在kubeflow0.7部署完後就包在裡面，可以直接使用，本身也可以單獨在K8S上透過kubectl安裝使用。
  * https://raw.githubusercontent.com/kubeflow/kfserving/master/install/0.2.2/kfserving.yaml
* 使用 KFServing 方法就是使用他提供的 CRD 來完成部署，並且只要提供模型的位置即可。
  * kubectl apply -f model.yaml
、、、
apiVersion: "serving.kubeflow.org/v1alpha2"
kind: "InferenceService"
metadata:
  name: "flowers-sample"
spec:
  default:
    predictor:
      tensorflow:
        storageUri: "gs://kfserving-samples/models/tensorflow/flowers"
、、、


* 需確認KFS是放在 EDGE端 還是Cloud端，目前看起來Training應該會放在cloud端。如果放在EDGE端，就要單獨安裝。
* 準備一套 applience 專門做 Kubeflow(KFS)的inference測試，KFServing不一定是佈署在這裡，applience應該只是被服務的，待實做後釐清架構。


2. Change lab Kubernetes cluster from R10(Wistron) machine room to CDC(R530) machine room



Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)

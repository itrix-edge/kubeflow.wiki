Skip to content
Search or jump to…

Pull requests
Issues
Marketplace
Explore
 
@kevin7674 
itrix-edge
/
kubeflow
1
0
0
 Code
 Issues 1
 Pull requests 0 Actions
 Projects 0
 Wiki
 Security 0
 Insights
 Settings
Editing Meeting minutes 20200601
Meeting minutes 20200601
 
    
Edit mode: 
Markdown

Kubeflow Inference 

* Kubeflow在Model Serving有提供幾種服務可以選
  * TensorFlow Serving
  * TensorFlow Batch Prediction
  * Pytorch Serving
  * NVIDIA Triton inference Server (TensrortRT)
  * Seldon Core Service
  * BentoML


* 目前會針對KFServing持續深入研究
  * Kubeflow 0.7 主要新功能 KFServing

  * Tensorflow Serving 只能支援 Tensorflow 產出的模型，KFServing 作為工具箱提供了通用的介面使KFServing盡力支援不同的 Framework。![](https://miro.medium.com/max/1400/0*7Golk6W36HfWWDtx)
    *KFServing 底層由 Knative 與 istio 實作，因此可以做到同時部署兩個版本的模型進行 金絲雀部署 (canary deployment) 。
    * 使用Istio(完成認證與權限管理，使Kubeflow可以達成Multi-user使用情境)(管理叢集內的服務網路路由，以及進入服務的外部連接)
    * Knative使用 Kubernetes與Istio的功能，提供更完整的Serverless平台。(自動擴展與調整工作負載的大小)(將運行服務(Running services)綁定到事件生態系統(Eventing ecosystems)(為函式、應用程式與容器建立事件。)
  * Tensorflow Serving 直接透過 Docker 部署服務沒辦法維護服務的可用性與彈性。 KFServing 搭配 Kubernetes ，服務將以 pod/service 存在，即可直接交由 Kubernetes 來維護 pod 生命週期，並且可以做到auto-sacling應付流量，或是rolling update( 0-down-time)來更新模型。

  * KFServing具有以下特點
      * Serverless ML inference
      * Canary rollout
      * Model Explanations
      * optional Pre/Post processing

  * KFS在Kubeflow 0.7部署完後就包在裡面，可以直接使用，本身也可以單獨在K8S上透過kubectl安裝使用。
```
TAG=0.2.2
CONFIG_URI=https://raw.githubusercontent.com/kubeflow/kfserving/master/install/$TAG/kfserving.yaml
kubectl apply -f ${CONFIG_URI}
```
  * 使用 KFServing 來部署模型的方法就是使用他提供的 CRD 來寫一個 CRD spec完成部署，並且只要提供模型的位置即可。
  * 在部署前須先在在 kubeflow namespace 標上 label
```
$ kubectl label namespace kubeflow serving.kubeflow.org/inferenceservice=enabled
```
  * kubectl apply -f model.yaml
```yml
apiVersion: "serving.kubeflow.org/v1alpha2"
kind: "InferenceService"
metadata:
  name: "flowers-sample"
spec:
  default:
    predictor:
      tensorflow:
        storageUri: "gs://kfserving-samples/models/tensorflow/flowers"
```


* 需確認我們的架構應用中KFServing是放在Edge端還是Cloud端，目前推測應該會連同整套Kubeflow放在cloud端。
* 準備一套Edge applience專門做Kubeflow(KFS)的inference測試，KFServing放在哪才能讓Edge端完成inference，待實做後釐清。

Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)

***
***
***


目前手邊有兩套 Applience 設定安裝已完成(包含TX2 router)

   需求:

1. 放在摸不到的地方 
    * 不要放在可以輕易重開機的地方來解決問題   
    * 討論過是否放在203的小房間，還是機房。
    * 其實現在開發階段還是需要放在手邊。但如果開發階段就要放在摸不到的地方，應該把目前辦公室桌上那兩套放進小房間。

2. 未來有一個NAT_IP對外網提供服務 
   * 針對小夫的軟體開發測試，如何讓兩套applience底下的應用服務能溝通，讓辦公室和機房的applience能夠模擬異地連線。  
   * 和IT開會討論，因為機殼還沒訂製現在是裸板狀態，空間不夠需要購買承板。另外還需要電源轉接頭(機房是220V插孔)。 
   * IT只需要提供NAT即可

3. 供Kubeflow測試使用 






Edit message
Write a small message here explaining this change. (Optional)
© 2020 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About

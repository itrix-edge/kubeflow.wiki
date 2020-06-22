Kubeflow Inference 

* KFServing:
  * 目前在kubeflow V1.0 中屬於第一次release的Beta版本。
  * 目前有許多已知的bug issues opening(大部份Bugs與Istio、Knativ整合有關，且不適用單獨安裝)，持續追蹤。
  * 下一個KFServing版本已出，預期會整合進下一個kubeflow版本，持續追蹤。
  * 依目前我們整個pipeline設計，從 training model--> Edge Client --> Inference  的串接整合方式，未來若要從TFServing改成KFServing可以容易替換。

* TFServing
  * 目前TFServing已是獨立的專案，且未來kubeflow不確定是否持續支援TFServing。
  * 目前透過kubeflow來部署會遇到許多問題，暫時不花時間研究，因為只差在Istio的服務整合，對pipeline的串接沒有影響。
  * 目前獨立安裝TFServing測試使用正常。

```
root@k8s-worker-r530:~# curl -d '{"instances": [1.0, 2.0, 5.0]}' -X POST http://10.172.21.101:8501/v1/models/half_plus_two:predict
{
    "predictions": [2.5, 3.0, 4.5
    ]
}
```
    * 接下來先專心研究storage的串接。


Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)



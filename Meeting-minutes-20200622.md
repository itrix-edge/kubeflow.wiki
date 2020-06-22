Kubeflow Inference 

* KFServing v0.2:
  * 目前在kubeflow v1.0 中屬於第一個release的Beta版本。
  * 現在有許多已知的bug issues opening(大部份Bugs與Istio、Knativ整合有關，使API無法導出，且獨立安裝後無法使用)，持續追蹤。
  * 下一個KFServing版本v0.3已出，預期會整合進下一個kubeflow版本，持續追蹤。
  * 依目前我們整個pipeline設計，從 training model--> Edge Client Agent--> Inference  的串接整合方式，未來若要從TFServing改成KFServing可以容易替換。

* TFServing
  * 目前TFServing已是獨立的專案，且未來kubeflow不確定是否持續支援TFServing。(Kubeflow v1.0關於TFserving手冊資料還在，但git上已拿掉相關目錄和範例yaml)
  * 測試透過kubeflow來部署TFServing會遇到許多問題，暫時不花時間研究，因為只差在Istio的服務整合，對pipeline的串接方式沒有影響。
  * 測試獨立安裝TFServing，使用本地model可以成功預測。
  * 接下來會測試focus在storage的串接。
  * Pytorch Serving
```
root@k8s-worker-r530:~# curl -d '{"instances": [1.0, 2.0, 5.0]}' -X POST http://10.172.21.101:8501/v1/models/half_plus_two:predict
{
    "predictions": [2.5, 3.0, 4.5
    ]
}
```



Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)



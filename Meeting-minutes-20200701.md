Kubeflow Inference 

* pytorch serve:
  * build pytorch serve docker image for CPU based.
  * running pytorch serve and expose service API
  * running a example inference

* 機房機櫃


```
root@k8s-worker-r530:~# curl -d '{"instances": [1.0, 2.0, 5.0]}' -X POST http://10.172.21.101:8501/v1/models/half_plus_two:predict
{
    "predictions": [2.5, 3.0, 4.5
    ]
}
```



Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)



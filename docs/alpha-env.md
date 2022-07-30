# Alpha 環境

## 平台基礎
* 雲服務權限設定 (GKE, GAR, GCS)
* GitLab repo 結構設計 (分離 CI 和 CD)
* 自動化流程 (.gitlab-ci.yml, runner)
* 第三方服務 (網域, 高防, 統計, 推送, 數據, 影音)

## K8s sub-systems
* gateway
  * cert-manager
  * ingress-controller
* logs
  * fluent-bit
  * elasticsearch-operator
* monitoring
  * grafana
  * prometheus-operator

## URL
* gateway
  * www.alpha.com
  * admin.alpha.com
  * m.alpha.com
  * h5.alpha.com
  * pc.alpha.com
  * app.alpha.com
* logs
  * kibana.alpha.com
* monitoring
  * grafana.alpha.com

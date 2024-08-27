目前开源镜像注册表 [distribution](https://github.com/distribution/distribution) 不支持使用阿里云对象存储[OSS](https://help.aliyun.com/zh/oss/product-overview)、腾讯云[COS](https://cloud.tencent.com/document/product/436)作为存储后端，详见：https://distribution.github.io/distribution/storage-drivers

测试文件如下：

`docker-compose.yml`
```yaml
services:
  registry:
    restart: always
    image: registry:2.8.3
    ports:
      - 5000:5000
    volumes:
      - ./data:/var/lib/registry
      - ./config.yml:/etc/docker/registry/config.yml
```
`config.yml`
```yaml
version: 0.1
log:
  fields:
    service: registry
storage:
  s3:
    accesskey: <accesskey>
    secretkey: <secretkey>
    region: <region>
    regionendpoint: <regionendpoint>
    bucket: <bucket>
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
```
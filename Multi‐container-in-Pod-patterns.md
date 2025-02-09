By ChatGPT
---

<html>
<body>
<!--StartFragment--><html><head></head><body><p>這三種模式（<strong>Sidecar</strong>、<strong>Adapter</strong>、<strong>Ambassador</strong>）都是 <strong>Service Mesh</strong> 和 <strong>微服務架構</strong> 中的常見設計模式，它們的主要目標是解耦功能、提升可觀測性、增強安全性，並讓服務之間的通訊更加靈活可控。</p>
<hr>
<h2><strong>1. Sidecar（輔助容器模式）</strong></h2>
<h3><strong>概念</strong></h3>
<ul>
<li><strong>Sidecar</strong>（邊車模式）指的是<strong>與主應用程式一起運行的獨立容器或進程</strong>，負責處理某些輔助功能，而不改動主應用程式的代碼。</li>
<li>它和主應用程式<strong>共享相同的 Pod（Kubernetes 環境）或主機</strong>，但作為獨立的進程運行。</li>
</ul>
<h3><strong>用途</strong></h3>
<ul>
<li><strong>服務代理（Service Proxy）</strong>：如 Envoy、Istio，用來攔截、管理、監控應用的網絡流量。</li>
<li><strong>日誌收集（Logging）</strong>：如 Fluentd，負責收集應用日誌並轉發到 ELK 或 Splunk。</li>
<li><strong>監控（Observability）</strong>：如 Prometheus Agent，收集指標數據並發送到 Prometheus Server。</li>
<li><strong>安全性（Security）</strong>：如 Istio Citadel，管理 TLS 加密和身份驗證。</li>
</ul>
<h3><strong>示例</strong></h3>
<p>Kubernetes 中的一個典型 <strong>Sidecar</strong>：</p>
<pre><code class="language-yaml">apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: main-app
      image: my-app:latest
    - name: sidecar-proxy
      image: envoyproxy/envoy:latest
</code></pre>
<p>這個 Pod 中：</p>
<ul>
<li><strong><code inline="">main-app</code></strong> 是主應用程式。</li>
<li><strong><code inline="">sidecar-proxy</code></strong> 是 Sidecar 容器，負責攔截流量並處理流量管理。</li>
</ul>
<h3><strong>特點</strong></h3>
<p>✅ <strong>與主應用共存</strong>（共享 Pod 或 VM）。<br>
✅ <strong>專注於輔助功能</strong>（如監控、代理、加密）。<br>
✅ <strong>無需修改主應用程式</strong>，提升可維護性。<br>
⛔ <strong>可能會增加運行開銷</strong>（多了一個進程/容器）。</p>
<hr>
<h2><strong>2. Adapter（適配器模式）</strong></h2>
<h3><strong>概念</strong></h3>
<ul>
<li><strong>Adapter（適配器）</strong> 是一種<strong>將不同協議或接口轉換為統一格式</strong>的設計模式，通常用於<strong>處理數據轉換</strong>或<strong>日誌收集</strong>。</li>
<li>在 <strong>Service Mesh（如 Istio）</strong> 中，Adapter 主要是 <strong>Mixer 的一部分</strong>，負責將收集的數據轉換並發送到不同的後端系統。</li>
</ul>
<h3><strong>用途</strong></h3>
<ul>
<li><strong>數據格式轉換</strong>：如 JSON 轉 XML，或者 Protobuf 轉 REST API。</li>
<li><strong>日誌與監控</strong>：如 Istio Mixer Adapter，將日誌轉發到 Prometheus 或 Zipkin。</li>
<li><strong>協議適配</strong>：讓舊系統與新系統兼容（如 SOAP → REST）。</li>
</ul>
<h3><strong>示例</strong></h3>
<p>在 Istio 1.x 中，Mixer 使用 Adapter 來處理監控數據：</p>
<pre><code class="language-yaml">apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
  name: prometheus
spec:
  adapter: prometheus
  connection:
    address: prometheus.istio-system.svc.cluster.local:42422
</code></pre>
<p>這裡，<code inline="">adapter: prometheus</code> 表示 Istio 會使用 Prometheus Adapter 來處理監控數據。</p>
<h3><strong>特點</strong></h3>
<p>✅ <strong>適用於多種後端系統</strong>（如 ELK、Prometheus、Datadog）。<br>
✅ <strong>統一數據格式</strong>，解決兼容性問題。<br>
⛔ <strong>可能增加一些延遲</strong>，因為需要轉換數據格式。<br>
⛔ <strong>在 Istio 1.5+ 之後 Mixer 被棄用</strong>，目前多使用 Telemetry API 替代。</p>
<hr>
<h2><strong>3. Ambassador（大使模式）</strong></h2>
<h3><strong>概念</strong></h3>
<ul>
<li><strong>Ambassador（大使）</strong> 是一種用於<strong>處理外部流量的代理（API Gateway）</strong>，它充當應用與外部世界之間的橋樑，負責安全性、負載均衡、身份驗證等功能。</li>
<li>Ambassador <strong>通常獨立運行，不與應用共存</strong>，但可以與 Sidecar 配合使用。</li>
</ul>
<h3><strong>用途</strong></h3>
<ul>
<li><strong>API Gateway（API 閘道）</strong>：如 Ambassador API Gateway、Kong、NGINX，負責請求轉發。</li>
<li><strong>安全與身份驗證</strong>：如 Traefik，處理 TLS 和 JWT 驗證。</li>
<li><strong>負載均衡</strong>：如 HAProxy，將請求分發到不同的服務。</li>
</ul>
<h3><strong>示例</strong></h3>
<p>Ambassador API Gateway 的 Kubernetes 配置：</p>
<pre><code class="language-yaml">apiVersion: getambassador.io/v2
kind: Mapping
metadata:
  name: my-service-mapping
spec:
  prefix: /my-service/
  service: my-service.default.svc.cluster.local
</code></pre>
<p>這樣，所有匹配 <code inline="">/my-service/</code> 的流量都會被 Ambassador 轉發到 <code inline="">my-service</code>。</p>
<h3><strong>特點</strong></h3>
<p>✅ <strong>適合暴露外部 API</strong>，保護內部服務。<br>
✅ <strong>支持 TLS、身份驗證、負載均衡</strong>。<br>
⛔ <strong>可能成為單點故障</strong>（需要高可用架構）。<br>
⛔ <strong>配置較為複雜</strong>（比 Sidecar 多）。</p>
<hr>
<h2><strong>比較總結</strong></h2>

模式 | 主要功能 | 典型工具 | 適用場景
-- | -- | -- | --
Sidecar（邊車） | 輔助功能（流量代理、監控、加密） | Envoy、Fluentd、Prometheus Agent | 與主應用一起運行，提供獨立的監控、安全、代理等功能
Adapter（適配器） | 數據轉換（格式轉換、協議轉換） | Istio Mixer Adapter | 將數據轉換為不同後端格式（如 Prometheus、Zipkin）
Ambassador（大使） | API Gateway（流量管理、安全） | Ambassador API Gateway、Kong、Traefik | 處理外部請求，提供負載均衡、身份驗證、流量控制


<hr>
<h2><strong>何時使用哪種模式？</strong></h2>
<p>✅ <strong>Sidecar</strong> → 需要在 <strong>微服務內部</strong> 提供<strong>監控、流量管理、安全</strong>（如 Istio、Envoy）。<br>
✅ <strong>Adapter</strong> → 需要<strong>數據格式轉換</strong>，特別是<strong>將數據輸出到不同的監控後端</strong>（如 Prometheus）。<br>
✅ <strong>Ambassador</strong> → 需要處理<strong>外部流量</strong>，負責<strong>身份驗證、流量控制、API 管理</strong>（如 Ambassador API Gateway）。</p>
<p>如果你正在使用 <strong>Kubernetes + Service Mesh</strong>，通常：</p>
<ul>
<li><strong>Sidecar（Envoy）</strong> 用於 <strong>內部流量管理</strong>。</li>
<li><strong>Adapter（Mixer/Telemetry）</strong> 用於 <strong>數據處理</strong>。</li>
<li><strong>Ambassador（API Gateway）</strong> 用於 <strong>外部請求處理</strong>。</li>
</ul>
<p>希望這樣的解釋對你有幫助！🎯 🚀</p></body></html><!--EndFragment-->
</body>
</html>
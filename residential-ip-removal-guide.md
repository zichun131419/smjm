# OpenClash住宅IP配置删除指南

## 任务概述
删除OpenClash配置文件中所有与住宅IP相关的出站规则和配置。

## 需要删除的内容

### 1. Proxies 部分中的住宅IP节点配置
**删除以下类型的节点配置：**
```yaml
- name: "住宅A"
  type: socks5
  server: residential-a.example.com
  port: 1080
  username: "user"
  password: "pass"
```

### 2. Proxy-groups 部分中的"住宅-TIKTOK"代理组定义
**删除整个代理组：**
```yaml
- name: "住宅-TIKTOK"
  type: select
  proxies:
    - "住宅A"
    - "VLESS-VPS-1"
```

### 3. Rules 部分中所有涉及住宅IP的规则
**删除以下类型的规则：**
```yaml
# SRC-IP-CIDR 映射到住宅A的规则
- SRC-IP-CIDR,192.168.1.100/32,住宅A
- SRC-IP-CIDR,192.168.1.101/32,住宅A

# 使用"住宅A"作为出站的规则
- DOMAIN-SUFFIX,tiktok.com,住宅-TIKTOK
- DOMAIN-SUFFIX,musical.ly,住宅-TIKTOK
```

## 需要保留的内容

### 1. Proxy-providers 中的机场订阅配置
```yaml
proxy-providers:
  Airport1:
    type: http
    url: "http://example.com/sub"
    interval: 3600
```

### 2. Proxies 中的 VLESS VPS 节点配置
```yaml
- name: "VLESS-VPS-1"
  type: vless
  server: vps.example.com
  port: 443
  uuid: 12345678-1234-1234-1234-123456789012
  flow: xtls-rprx-vision
  tls: true
  sni: vps.example.com
```

### 3. "中继组"代理组配置
```yaml
- name: "中继组"
  type: select
  proxies:
    - "VLESS-VPS-1"
    - "机场1-节点1"
    - "DIRECT"
```

### 4. 所有其他DNS、规则集和路由规则
```yaml
dns:
  enable: true
  ipv6: false
  listen: 0.0.0.0:53
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "localhost"

# 其他规则保持不变
- DOMAIN-SUFFIX,google.com,中继组
- DOMAIN-KEYWORD,facebook,中继组
- DOMAIN-SUFFIX,youtube.com,中继组
- DOMAIN-SUFFIX,github.com,中继组
- MATCH,中继组
```

## 修改后验证

### 配置文件格式检查
1. 使用 YAML 格式验证工具检查语法
2. 确保没有缩进错误
3. 验证所有引用的代理名称都存在

### 配置完整性验证
1. 检查所有代理组中的proxies引用是否有效
2. 确认DNS配置正确
3. 验证路由规则没有引用已删除的代理

## 示例脚本

```javascript
// 删除住宅IP配置的示例脚本
function removeResidentialIPConfig(config) {
  // 1. 删除住宅IP相关的代理节点
  config.proxies = config.proxies.filter(proxy => 
    !proxy.name.includes('住宅') && 
    proxy.type !== 'socks5' || 
    !proxy.server.includes('residential')
  );

  // 2. 删除住宅-TIKTOK代理组
  config['proxy-groups'] = config['proxy-groups'].filter(group => 
    group.name !== '住宅-TIKTOK'
  );

  // 3. 删除涉及住宅IP的规则
  config.rules = config.rules.filter(rule => {
    // 删除包含住宅A或住宅-TIKTOK的规则
    if (rule.includes('住宅A') || rule.includes('住宅-TIKTOK')) {
      return false;
    }
    
    // 删除SRC-IP-CIDR映射到住宅的规则
    if (rule.startsWith('SRC-IP-CIDR') && 
        (rule.includes('住宅A') || rule.includes('住宅-TIKTOK'))) {
      return false;
    }
    
    return true;
  });

  return config;
}
```

## 注意事项

1. **备份原配置**：在修改前务必备份原始配置文件
2. **逐步验证**：修改后逐步验证每个部分的正确性
3. **测试连通性**：修改后测试网络连通性确保配置生效
4. **监控日志**：观察OpenClash日志确保没有错误
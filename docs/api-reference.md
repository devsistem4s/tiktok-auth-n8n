# Referência da API TikTok

## 📚 Visão Geral

Este documento detalha os endpoints da API TikTok utilizados no fluxo n8n.

## 🔐 Autenticação OAuth 2.0

### Endpoint de Autorização
```
GET https://www.tiktok.com/v2/auth/authorize/
```

**Parâmetros Query:**
| Parâmetro | Tipo | Obrigatório | Descrição |
|-----------|------|-------------|-----------|
| `client_key` | string | ✅ | Client Key da aplicação |
| `response_type` | string | ✅ | Sempre `code` |
| `scope` | string | ✅ | Permissões solicitadas |
| `redirect_uri` | string | ✅ | URI de redirecionamento |
| `state` | string | ❌ | Valor para validação CSRF |

**Exemplo:**
```
https://www.tiktok.com/v2/auth/authorize/?client_key=seu_client_key&response_type=code&scope=user.info.basic,video.publish,video.upload&redirect_uri=https%3A%2F%2Fseu-dominio.com%2Fcallback&state=random123
```

### Troca de Token
```
POST https://open.tiktokapis.com/v2/oauth/token/
```

**Headers:**
```
Content-Type: application/x-www-form-urlencoded
```

**Body (form-urlencoded):**
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `client_key` | string | ✅ | Client Key da aplicação |
| `client_secret` | string | ✅ | Client Secret da aplicação |
| `code` | string | ✅ | Código recebido do callback |
| `grant_type` | string | ✅ | Sempre `authorization_code` |
| `redirect_uri` | string | ✅ | Mesma URI usada na autorização |

**Resposta de Sucesso:**
```json
{
  "access_token": "act.example12345Example12345Example",
  "expires_in": 86400,
  "refresh_token": "rft.example12345Example12345Example",
  "refresh_expires_in": 31536000,
  "scope": "user.info.basic,video.upload",
  "token_type": "Bearer"
}
```

## 📹 Upload de Vídeo

### Inicializar Upload via URL
```
POST https://open.tiktokapis.com/v2/post/publish/video/init/
```

**Headers:**
```
Authorization: Bearer {access_token}
Content-Type: application/json; charset=UTF-8
```

**Body (JSON):**
```json
{
  "post_info": {
    "title": "Título do vídeo",
    "privacy_level": "SELF_ONLY",
    "disable_duet": false,
    "disable_comment": false,
    "disable_stitch": false,
    "video_cover_timestamp_ms": 1000
  },
  "source_info": {
    "source": "PULL_FROM_URL",
    "video_url": "https://exemplo.com/video.mp4"
  }
}
```

**Parâmetros do post_info:**
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `title` | string | ✅ | Título do vídeo (máx. 150 chars) |
| `privacy_level` | string | ✅ | `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `SELF_ONLY` |
| `disable_duet` | boolean | ❌ | Desabilitar duetos |
| `disable_comment` | boolean | ❌ | Desabilitar comentários |
| `disable_stitch` | boolean | ❌ | Desabilitar stitch |
| `video_cover_timestamp_ms` | integer | ❌ | Timestamp para thumbnail (ms) |

**Parâmetros do source_info:**
| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `source` | string | ✅ | `PULL_FROM_URL` ou `FILE_UPLOAD` |
| `video_url` | string | ✅* | URL do vídeo (*obrigatório para PULL_FROM_URL) |

**Resposta de Sucesso:**
```json
{
  "data": {
    "publish_id": "v_pub_123456789"
  },
  "error": {
    "code": "ok",
    "message": "",
    "log_id": "202310101234567890123456789012345"
  }
}
```

### Verificar Status do Upload
```
POST https://open.tiktokapis.com/v2/post/publish/status/fetch/
```

**Headers:**
```
Authorization: Bearer {access_token}
Content-Type: application/json; charset=UTF-8
```

**Body (JSON):**
```json
{
  "publish_id": "v_pub_123456789"
}
```

**Resposta:**
```json
{
  "data": {
    "status": "PROCESSING_DOWNLOAD",
    "fail_reason": ""
  },
  "error": {
    "code": "ok",
    "message": "",
    "log_id": "202310101234567890123456789012345"
  }
}
```

**Status Possíveis:**
- `PROCESSING_DOWNLOAD` - Baixando vídeo da URL
- `PROCESSING_UPLOAD` - Processando upload
- `PUBLISH_COMPLETE` - Publicação concluída
- `FAILED` - Falha no processo

## 👤 Informações do Usuário

### Obter Informações Básicas
```
POST https://open.tiktokapis.com/v2/user/info/
```

**Headers:**
```
Authorization: Bearer {access_token}
Content-Type: application/json; charset=UTF-8
```

**Body (JSON):**
```json
{
  "fields": ["open_id", "union_id", "avatar_url", "display_name", "username"]
}
```

**Resposta:**
```json
{
  "data": {
    "user": {
      "open_id": "user123456789",
      "union_id": "union123456789",
      "avatar_url": "https://example.com/avatar.jpg",
      "display_name": "Nome do Usuário",
      "username": "username123"
    }
  },
  "error": {
    "code": "ok",
    "message": "",
    "log_id": "202310101234567890123456789012345"
  }
}
```

## 🔍 Códigos de Erro Comuns

### Erros de Autenticação
| Código | Descrição | Solução |
|--------|-----------|---------|
| `access_token_invalid` | Token inválido ou expirado | Renovar token |
| `permission_denied` | Permissão insuficiente | Verificar scopes |
| `rate_limit_exceeded` | Limite de taxa excedido | Aguardar e tentar novamente |

### Erros de Upload
| Código | Descrição | Solução |
|--------|-----------|---------|
| `video_too_large` | Vídeo muito grande | Reduzir tamanho do arquivo |
| `invalid_video_format` | Formato não suportado | Usar MP4, MOV, MPEG, 3GP, AVI |
| `video_too_short` | Vídeo muito curto | Mínimo 3 segundos |
| `video_too_long` | Vídeo muito longo | Máximo 10 minutos |

## 📏 Limites e Restrições

### Limites de Vídeo
- **Tamanho máximo**: 4GB
- **Duração**: 3 segundos a 10 minutos
- **Formatos suportados**: MP4, MOV, MPEG, 3GP, AVI
- **Resolução**: Mínimo 480x480, máximo 1920x1080
- **Taxa de quadros**: Máximo 60 FPS

### Limites de API
- **Rate limit**: 100 requisições por minuto por usuário
- **Upload diário**: 10 vídeos por dia por usuário
- **Título**: Máximo 150 caracteres

### Requisitos de URL
- **Protocolo**: HTTPS obrigatório
- **Acessibilidade**: URL deve ser publicamente acessível
- **Timeout**: Máximo 30 segundos para download

## 🔗 Links Úteis

- [Documentação Oficial TikTok API](https://developers.tiktok.com/doc/)
- [Console de Desenvolvedor](https://developers.tiktok.com/apps/)
- [Guia OAuth 2.0](https://developers.tiktok.com/doc/login-kit-web/)
- [Referência de Erros](https://developers.tiktok.com/doc/content-posting-api-reference-error-codes/)
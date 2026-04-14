# 🔧 Guia de Configuração Rápida

## ⚡ Configuração em 5 Minutos

### 1. Obter Credenciais TikTok
1. Acesse [TikTok for Developers](https://developers.tiktok.com/)
2. Crie uma aplicação
3. Anote o **Client Key** e **Client Secret**
4. Configure redirect URI: `https://SEU_DOMINIO/webhook/tiktok/auth/callback`

### 2. Configurar o Fluxo n8n

#### Campos Obrigatórios para Substituir:

**No arquivo `tiktok-integration-workflow.json`:**

| Campo | Localização | Substituir por |
|-------|-------------|----------------|
| `SEU_CLIENT_KEY_AQUI` | Nó "Get Token" | Seu Client Key do TikTok |
| `SEU_CLIENT_SECRET_AQUI` | Nó "Get Token" | Seu Client Secret do TikTok |
| `SEU_DOMINIO` | Nós "Get Token" e "Serve HTML Page" | Seu domínio público do n8n |
| `EXEMPLO.com/seu-video.mp4` | Nó "Init Upload (URL)" | URL do seu vídeo de teste |

#### Exemplo de Configuração:

**Antes:**
```json
"client_key": "SEU_CLIENT_KEY_AQUI"
```

**Depois:**
```json
"client_key": "abc123def456ghi789"
```

### 3. URLs dos Webhooks

Após configurar, seus webhooks estarão em:
- **Login**: `https://seu-dominio.com/webhook/tiktok-login`
- **Callback**: `https://seu-dominio.com/webhook/tiktok/auth/callback`

### 4. Teste Rápido

1. Importe o fluxo no n8n
2. Ative o workflow
3. Acesse: `https://seu-dominio.com/webhook/tiktok-login`
4. Clique em "Connect TikTok"
5. Autorize a aplicação
6. Copie o access_token retornado

## 🚨 Checklist de Configuração

- [ ] Aplicação TikTok criada
- [ ] Client Key e Secret obtidos
- [ ] Redirect URI configurado no TikTok
- [ ] Campos substituídos no JSON
- [ ] Fluxo importado no n8n
- [ ] Workflow ativado
- [ ] Webhooks testados
- [ ] Token obtido com sucesso

## 🔍 Verificação Rápida

Execute este teste para verificar se tudo está funcionando:

```bash
# Teste o webhook de login
curl https://seu-dominio.com/webhook/tiktok-login

# Deve retornar uma página HTML com botão do TikTok
```

## ❌ Problemas Comuns

| Erro | Causa | Solução |
|------|-------|---------|
| "Invalid redirect_uri" | URI não configurada no TikTok | Adicionar URI exata no dashboard TikTok |
| "Invalid client" | Credenciais incorretas | Verificar Client Key e Secret |
| "Webhook not found" | Workflow não ativo | Ativar o workflow no n8n |
| "SSL required" | Domínio sem HTTPS | Configurar certificado SSL |

## 🎯 Próximos Passos

Após a configuração básica:

1. **Teste o upload de vídeo** - Substitua a URL do vídeo de exemplo
2. **Configure monitoramento** - Adicione logs e notificações
3. **Implemente automação** - Conecte com outros sistemas
4. **Adicione validações** - Verifique formatos e tamanhos de vídeo

## 📞 Suporte

Se precisar de ajuda:
- Consulte o [Guia Detalhado](docs/setup-guide.md)
- Verifique a [Referência da API](docs/api-reference.md)
- Veja os [Exemplos](examples/video-upload-example.md)
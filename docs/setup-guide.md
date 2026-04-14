# Guia Detalhado de Configuração

## 📋 Pré-requisitos

### 1. Conta TikTok for Developers
- Acesse [TikTok for Developers](https://developers.tiktok.com/)
- Faça login com sua conta TikTok
- Complete o processo de verificação de desenvolvedor

### 2. Instância n8n
- n8n instalado e funcionando
- Domínio público configurado (necessário para webhooks)
- HTTPS habilitado (obrigatório para OAuth)

## 🔧 Configuração Passo a Passo

### Etapa 1: Criar Aplicação TikTok

1. **Acesse o Dashboard**
   - Vá para [TikTok for Developers](https://developers.tiktok.com/)
   - Clique em "Manage Apps"

2. **Criar Nova Aplicação**
   - Clique em "Create an App"
   - Preencha as informações:
     - **App Name**: Nome da sua aplicação
     - **App Description**: Descrição do propósito
     - **Category**: Selecione a categoria apropriada

3. **Configurar Permissões**
   - Vá para "App Settings" > "Scopes"
   - Ative as seguintes permissões:
     - ✅ `user.info.basic` - Informações básicas do usuário
     - ✅ `video.publish` - Publicar vídeos
     - ✅ `video.upload` - Upload de vídeos

4. **Configurar Redirect URI**
   - Vá para "App Settings" > "Redirect URIs"
   - Adicione: `https://SEU_DOMINIO/webhook/tiktok/auth/callback`
   - **Importante**: Substitua `SEU_DOMINIO` pelo seu domínio real

5. **Obter Credenciais**
   - Anote o **Client Key** (público)
   - Anote o **Client Secret** (privado - mantenha seguro!)

### Etapa 2: Configurar n8n

#### 2.1 Importar o Fluxo

1. **Baixar o Arquivo**
   - Baixe `tiktok-integration-workflow.json` deste repositório

2. **Importar no n8n**
   - Abra seu n8n
   - Vá em "Workflows" > "Import from File"
   - Selecione o arquivo JSON
   - Clique em "Import"

#### 2.2 Configurar Credenciais

**Nó: "Get Token"**
```json
{
  "client_key": "seu_client_key_aqui",
  "client_secret": "seu_client_secret_aqui",
  "redirect_uri": "https://seu-dominio.com/webhook/tiktok/auth/callback"
}
```

**Nó: "Serve HTML Page"**
- Localize a URL no HTML
- Substitua `SEU_CLIENT_KEY_AQUI` pelo seu Client Key
- Substitua `SEU_DOMINIO` pelo seu domínio

#### 2.3 Ativar Webhooks

1. **Ativar o Fluxo**
   - Clique no botão "Active" no canto superior direito

2. **Testar Webhooks**
   - Acesse: `https://seu-dominio.com/webhook/tiktok-login`
   - Deve aparecer a página de login do TikTok

## 🔍 Verificação da Configuração

### Checklist de Configuração

- [ ] Aplicação TikTok criada e aprovada
- [ ] Client Key e Client Secret obtidos
- [ ] Redirect URI configurado corretamente
- [ ] Permissões necessárias ativadas
- [ ] Fluxo n8n importado
- [ ] Credenciais configuradas nos nós
- [ ] Webhooks ativos e acessíveis
- [ ] HTTPS funcionando

### Teste Básico

1. **Acesse o webhook de login**:
   ```
   https://seu-dominio.com/webhook/tiktok-login
   ```

2. **Verifique se aparece**:
   - Página HTML com botão "Connect TikTok"
   - Botão redireciona para TikTok

3. **Complete o fluxo**:
   - Clique em "Connect TikTok"
   - Autorize a aplicação no TikTok
   - Deve retornar com o token de acesso

## 🚨 Problemas Comuns

### Erro: "Invalid redirect_uri"
**Causa**: URI de redirecionamento não configurado corretamente
**Solução**: 
- Verifique se a URI está exatamente igual no TikTok e no n8n
- Certifique-se de usar HTTPS
- Não inclua parâmetros extras na URI

### Erro: "Invalid client credentials"
**Causa**: Client Key ou Secret incorretos
**Solução**:
- Verifique se copiou as credenciais corretamente
- Certifique-se de não ter espaços extras
- Confirme se a aplicação está ativa no TikTok

### Webhook não funciona
**Causa**: Domínio não acessível ou HTTPS não configurado
**Solução**:
- Teste se o domínio está acessível publicamente
- Verifique se o certificado SSL está válido
- Confirme se o n8n está rodando na porta correta

### Token expirado
**Causa**: Tokens TikTok têm tempo de vida limitado
**Solução**:
- Implemente refresh token (não incluído neste exemplo básico)
- Refaça o processo de autenticação quando necessário

## 🔒 Segurança

### Boas Práticas

1. **Nunca exponha credenciais**
   - Use variáveis de ambiente
   - Não commite secrets no Git
   - Rotacione credenciais regularmente

2. **Valide tokens**
   - Sempre verifique se o token é válido antes de usar
   - Implemente tratamento de erro para tokens expirados

3. **Use HTTPS**
   - Obrigatório para OAuth
   - Protege dados em trânsito

4. **Limite permissões**
   - Solicite apenas as permissões necessárias
   - Revise periodicamente as permissões da aplicação

## 📞 Suporte

Se encontrar problemas:

1. **Verifique os logs do n8n**
2. **Consulte a documentação oficial**:
   - [TikTok API Docs](https://developers.tiktok.com/doc/)
   - [n8n Documentation](https://docs.n8n.io/)
3. **Abra uma issue** neste repositório com detalhes do erro
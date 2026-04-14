# Exemplos de Uso - Upload de Vídeo

## 📹 Exemplos Práticos

### Exemplo 1: Upload Básico via URL

**Configuração do Nó "Init Upload (URL)":**
```json
{
  "post_info": {
    "title": "Meu primeiro vídeo via n8n",
    "privacy_level": "SELF_ONLY"
  },
  "source_info": {
    "source": "PULL_FROM_URL",
    "video_url": "https://exemplo.com/meu-video.mp4"
  }
}
```

### Exemplo 2: Upload com Configurações Avançadas

```json
{
  "post_info": {
    "title": "Vídeo promocional da empresa",
    "privacy_level": "PUBLIC_TO_EVERYONE",
    "disable_duet": false,
    "disable_comment": false,
    "disable_stitch": true,
    "video_cover_timestamp_ms": 2000
  },
  "source_info": {
    "source": "PULL_FROM_URL",
    "video_url": "https://cdn.empresa.com/promocional.mp4"
  }
}
```

### Exemplo 3: Upload Privado para Teste

```json
{
  "post_info": {
    "title": "Teste de integração - Não publicar",
    "privacy_level": "SELF_ONLY",
    "disable_duet": true,
    "disable_comment": true,
    "disable_stitch": true
  },
  "source_info": {
    "source": "PULL_FROM_URL",
    "video_url": "https://storage.exemplo.com/teste-video.mp4"
  }
}
```

## 🔄 Fluxos de Automação

### Fluxo 1: Upload Automático de Conteúdo

**Cenário**: Automatizar upload de vídeos de uma pasta do Google Drive

**Nós Adicionais Necessários:**
1. **Google Drive Trigger** - Monitora nova pasta
2. **Get File URL** - Obtém URL pública do arquivo
3. **Format Title** - Formata título baseado no nome do arquivo
4. **TikTok Upload** - Usa o fluxo existente

**Exemplo de Configuração:**
```javascript
// Nó "Format Title"
const fileName = $('Google Drive Trigger').item.json.name;
const title = fileName.replace(/\.[^/.]+$/, "").replace(/_/g, " ");
return { title: title };
```

### Fluxo 2: Upload Programado

**Cenário**: Publicar vídeos em horários específicos

**Nós Adicionais:**
1. **Cron Trigger** - Agenda execução
2. **Spreadsheet** - Lista de vídeos para publicar
3. **Filter** - Verifica se é hora de publicar
4. **TikTok Upload** - Executa upload

**Configuração do Cron:**
```
0 9,15,21 * * * // Executa às 9h, 15h e 21h todos os dias
```

### Fluxo 3: Upload com Moderação

**Cenário**: Revisar vídeos antes da publicação

**Nós Adicionais:**
1. **Upload Request** - Recebe solicitação de upload
2. **Send Approval Email** - Envia email para aprovação
3. **Wait for Webhook** - Aguarda aprovação/rejeição
4. **Conditional Upload** - Publica apenas se aprovado

## 📊 Monitoramento e Logs

### Exemplo de Log Personalizado

**Nó "Custom Log":**
```javascript
const uploadData = $('Init Upload (URL)').item.json;
const logEntry = {
  timestamp: new Date().toISOString(),
  publish_id: uploadData.data.publish_id,
  title: $('Set Video Info').item.json.title,
  status: uploadData.error.code === 'ok' ? 'success' : 'failed',
  error: uploadData.error.message
};

// Salvar em banco de dados ou arquivo
return { log: logEntry };
```

### Verificação de Status

**Nó "Check Upload Status":**
```javascript
// Aguardar 30 segundos antes de verificar
await new Promise(resolve => setTimeout(resolve, 30000));

const publishId = $('Init Upload (URL)').item.json.data.publish_id;
return { 
  publish_id: publishId,
  check_time: new Date().toISOString()
};
```

## 🚨 Tratamento de Erros

### Exemplo de Retry Logic

**Nó "Retry Upload":**
```javascript
const maxRetries = 3;
const currentAttempt = $node.context.get('attempt') || 1;

if (currentAttempt <= maxRetries) {
  $node.context.set('attempt', currentAttempt + 1);
  
  // Log da tentativa
  console.log(`Tentativa ${currentAttempt} de ${maxRetries}`);
  
  return $input.all();
} else {
  throw new Error('Máximo de tentativas excedido');
}
```

### Notificação de Erro

**Nó "Error Notification":**
```javascript
const error = $('Init Upload (URL)').item.json.error;
const videoTitle = $('Set Video Info').item.json.title;

if (error.code !== 'ok') {
  return {
    subject: `Erro no upload: ${videoTitle}`,
    message: `Falha ao fazer upload do vídeo "${videoTitle}". Erro: ${error.message}`,
    timestamp: new Date().toISOString()
  };
}
```

## 🎯 Casos de Uso Específicos

### E-commerce: Vídeos de Produtos

```json
{
  "post_info": {
    "title": "{{ $json.product_name }} - Disponível agora!",
    "privacy_level": "PUBLIC_TO_EVERYONE",
    "disable_duet": false,
    "disable_comment": false
  },
  "source_info": {
    "source": "PULL_FROM_URL",
    "video_url": "{{ $json.product_video_url }}"
  }
}
```

### Educação: Aulas Automáticas

```json
{
  "post_info": {
    "title": "Aula {{ $json.lesson_number }}: {{ $json.lesson_title }}",
    "privacy_level": "MUTUAL_FOLLOW_FRIENDS",
    "disable_duet": true,
    "disable_stitch": true
  },
  "source_info": {
    "source": "PULL_FROM_URL",
    "video_url": "{{ $json.lesson_video_url }}"
  }
}
```

### Marketing: Campanhas Sazonais

```javascript
// Nó "Seasonal Content"
const now = new Date();
const month = now.getMonth() + 1;

let hashtags = "";
if (month === 12) hashtags = "#natal #fimdeano";
else if (month === 6) hashtags = "#festasjuninas";
else if (month === 10) hashtags = "#halloween";

return {
  title: `${$json.base_title} ${hashtags}`,
  seasonal_tags: hashtags
};
```

## 📱 Integração com Outras Plataformas

### Cross-posting para Múltiplas Redes

**Fluxo Paralelo:**
1. **TikTok Upload** - Upload para TikTok
2. **Instagram Reels** - Mesmo vídeo para Instagram
3. **YouTube Shorts** - Upload para YouTube
4. **Twitter Video** - Post no Twitter

### Sincronização com CMS

**Webhook de Publicação:**
```javascript
// Quando vídeo é publicado no CMS
const cmsData = $('CMS Webhook').item.json;

return {
  title: cmsData.title,
  video_url: cmsData.video_file.url,
  tags: cmsData.tags.join(' '),
  scheduled_time: cmsData.publish_date
};
```

## 🔧 Configurações Avançadas

### Upload Condicional por Horário

```javascript
// Só publica em horários de pico
const now = new Date();
const hour = now.getHours();
const isPeakTime = (hour >= 18 && hour <= 22) || (hour >= 12 && hour <= 14);

if (!isPeakTime) {
  throw new Error('Fora do horário de pico - reagendar');
}

return $input.all();
```

### Personalização por Audiência

```javascript
// Adapta conteúdo baseado na audiência
const audience = $('Get Audience Data').item.json.primary_demographic;

let privacy_level = "PUBLIC_TO_EVERYONE";
let title_suffix = "";

if (audience === "teens") {
  title_suffix = " #teen #jovem";
} else if (audience === "adults") {
  privacy_level = "MUTUAL_FOLLOW_FRIENDS";
  title_suffix = " #adulto #profissional";
}

return {
  privacy_level,
  title: $json.base_title + title_suffix
};
```

## 📈 Métricas e Analytics

### Tracking de Performance

```javascript
// Salvar métricas de upload
const uploadResult = $('Init Upload (URL)').item.json;
const metrics = {
  upload_id: uploadResult.data.publish_id,
  upload_time: new Date().toISOString(),
  video_title: $json.title,
  video_url: $json.video_url,
  success: uploadResult.error.code === 'ok'
};

// Enviar para sistema de analytics
return { metrics };
```
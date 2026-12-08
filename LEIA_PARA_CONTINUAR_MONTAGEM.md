# VARAL AUTOMATICO SENAI — CONTEXTO PARA CONTINUAR MONTAGEM

## Origem do codigo
- Copia da versao R6 enviada pelo usuario no ZIP `Varal_SENAI_R6_Ultimo_Estado_2026-12-02(2).zip`.
- Esta versao de codigo foi identificada na conversa como a base do commit Git `7480936` enviado para https://github.com/spongasamuel10-art/VaralProjeto (publico, segundo usuario).
- Site usado nos testes: https://projeto-varal-ca245.web.app
- OBS: este pacote NAO foi baixado diretamente do Firebase Hosting; nao comprova que nao ocorreu um deploy posterior. Se tiver sido alterado apos o backup, obter os arquivos do projeto local atualizado.

## Situacao confirmada no chat em 03/12/2026
- Site no telefone indicava ESP32 online via Firebase.
- O comando PARAR havia sido aceito e registrado no historico de eventos.
- A situacao no PC do SENAI era exibida erroneamente como offline, provavelmente por relogio de Windows incorreto; no celular indicava online.
- Sensor de chuva, fins de curso, placa relés e motor AINDA NAO foram validados em circuito real.
- Comandos RECOLHER / ESTENDER estao intencionalmente bloqueados. NAO remover trava para iniciar a montagem.
- `HARDWARE_VALIDADO = false` em include/config.h; protecao tambem existe na interface site_online/online.js.

## Pinagem do codigo R6 (validar circuito antes de alimentar)
- GPIO27: saida digital DO do sensor de chuva FC-37/LM393, sensor alimentado com 3V3.
- GPIO32: OUT do fim de curso externo (roupas recolhidas).
- GPIO33: OUT do fim de curso interno (roupas estendidas).
- GPIO25: comando RECOLHER, via resistor de 2,2 kohm + BC337 e resistor pull-down de 10 kohm para IN1 do rele (K1).
- GPIO26: comando ESTENDER, mesmo circuito para IN2 (K2).
- Relés alimentados com 5 V separados; verificar entrada ativa LOW e os bornes COM / NO / NC antes de ligar motor.
- Sensores previstos como ativo em nivel LOW; confirmar em bancada SEM MOTOR conectado.
- Espera 60 segundos de sensor seco antes de estender automaticamente; tempo maximo inicial de motor = 4000 ms (ainda nao calibrado).

## Montagem e seguranca
- Montar/testar primeiro ESP32 + sensores, depois relés sem motor e somente depois o motor em alimentacao DC apropriada com limitacao de corrente, fusivel e corte fisico.
- Nao aplicar 5 V no pino 3V3 da ESP32 e nao ligar 127/220 V a este prototipo.
- Site remoto usa Firebase, nao exige PC ligado nem mesma rede local; ESP32 precisa de Wi-Fi com internet.
- O site remoto nao fica "embarcado" na ESP32; o firmware controla sensores/atuadores e sincroniza com Firebase.
- Os comandos de movimento so devem ser liberados quando fiação, fontes, polaridade, fins de curso, relés e curso mecanico forem validados fisicamente.

## Cuidados ao reutilizar o projeto
- Arquivo privado `include/secrets.h` foi EXCLUIDO deste pacote. Para gravar um firmware em outra placa, deve ser recriado localmente com as credenciais proprias, sem compartilha-las em chat/repositórios.
- `database.rules.json` deste backup inclui UID placeholder. NAO publicar as regras desse arquivo sem verificar o estado real no Firebase e a politica de autorizacao.
- O repositorio GitHub e o Firebase devem ser tratados como sistemas diferentes; fazer push nao faz deploy automaticamente.

## Arquivos relevantes
- `site_online/index.html`, `style.css`, `online.js`, `config.js`: site Firebase.
- `include/config.h`, `src/main.cpp`: configuracao de pinos e controle fisico.
- `include/firebase_cloud.h`, `include/firebase_ca.h`: acesso HTTPS da ESP32 ao Firebase.
- `firebase.json`: deploy Firebase Hosting da pasta `site_online`.
- `platformio.ini`: configuracao de compilacao ESP32.

# ChuvaBR — Radar meteorológico do Brasil

Projeto **educativo e não comercial**, pensado para funcionar no GitHub Pages sem backend e com boa usabilidade no celular.

## O que já funciona na versão 1.0

- Mapa interativo do Brasil (Leaflet e mapa-base CARTO/OSM).
- Radar observado: sequência dos quadros disponíveis das **últimas 2 horas** via RainViewer.
- Botão reproduzir/pausar animação do radar; seletor de horários.
- Previsão de precipitação de **0 a +120 minutos**, em passos de 15 minutos, com uma grade aproximada cobrindo o Brasil, via Open-Meteo.
- Busca de cidades brasileiras, meteorologia estimada da cidade e chuva estimada para as próximas 1h/2h.
- Seleção de local ao tocar no mapa, atualização manual e automática, opacidade e interface responsiva.

## IMPORTANTE: o que os dados significam

- **Radar = observações históricas recentes**, não previsão. A RainViewer pode apresentar atraso e regiões sem cobertura. A API pública não fornece previsão de radar desde 01/01/2026.
- **+2h = previsão numérica estimada** a partir de Open-Meteo. A grade nacional tem espaçamento aproximado de 250 km, e os pontos são suavizados graficamente. **Não é um radar projetado, nem um mapa de chuva com precisão de bairro.** No Brasil, dados de 15 minutos podem ser interpolados a partir de modelos horários, não observações de alta frequência.
- No painel de cidades, temperatura, umidade relativa e vento são valores **do modelo meteorológico**. A soma em 2 horas é estimativa.
- Isso **não é um aplicativo de alerta de emergência**. Para riscos, use canais oficiais da Defesa Civil e INMET.
- A presença do El Niño não permite prever a chuva exata de uma determinada cidade nas próximas horas; monitoramento do ENSO exigiria outro módulo e outras fontes.

## Publicar no GitHub Pages (pelo celular ou computador)

1. Crie um repositório **público** no GitHub, por exemplo `chuva-br`.
2. Use **Add file → Upload files** para enviar o arquivo `index.html` para a pasta principal (raiz) do repositório. No celular, pode ser necessário usar a versão para computador do navegador.
3. Em **Settings → Pages**, selecione **Deploy from a branch**.
4. Escolha `main` e `/ (root)` e clique em **Save**.
5. Abra `https://SEU-USUARIO.github.io/chuva-br/` após a publicação.

Você pode usar **somente `index.html`**. Não há npm, chave privada, conta de API ou servidor a configurar.

## Fontes e bibliotecas

- **RainViewer**: https://www.rainviewer.com/api.html (licença de uso pessoal/educativo, limite vigente de tiles, atribuição obrigatória)
- **Open-Meteo**: https://open-meteo.com/en/docs e https://open-meteo.com/en/terms (free API para uso não comercial, CC BY 4.0)
- **Leaflet**: https://leafletjs.com/ (licença BSD-2-Clause)
- **Leaflet.heat**: https://github.com/Leaflet/Leaflet.heat (licença BSD-2-Clause)
- **CARTO**: https://carto.com/attributions
- **OpenStreetMap**: https://www.openstreetmap.org/copyright

A aplicação carrega dados e bibliotecas de CDNs. Precisa de internet e pode ficar parcialmente indisponível se os fornecedores alterarem endpoints, limites ou disponibilidades. Para alto volume de acessos, use backend com cache e negocie as licenças conforme necessário.

## Ideias para versões futuras

- Alertas oficiais do INMET/Defesa Civil com fontes e timestamps.
- Camada de imagens de satélite GOES/INPE.
- Fontes nacionais de radar com cobertura e licenciamento confirmados.
- Comparação de previsão com histórico e melhoria de modelos.
- Modo ENSO: condições de El Niño/La Niña **separado de previsão de chuva de 2h**.

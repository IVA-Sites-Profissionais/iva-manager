# IVA Manager

Painel pessoal e temporário de gestão operacional da IVA.

## Stack
- Vue 3 + Vite
- Bootstrap 5 + Bootstrap Icons
- `localStorage` para persistência no navegador

## Executar localmente

```bash
npm install
npm run dev
```

## Gerar build de produção

```bash
npm run build
npm run preview
```

O conteúdo de produção fica em `dist/`.

## Publicar na Vercel

1. Envie este projeto para um repositório GitHub.
2. Na Vercel, importe o repositório.
3. Framework Preset: **Vite**.
4. Build Command: `npm run build`.
5. Output Directory: `dist`.
6. Deploy.

Não são necessárias variáveis de ambiente.

## Dados e privacidade

- Não existe login nem backend.
- Tarefas, projetos e planejamento são armazenados no `localStorage` do navegador.
- Os dados não são sincronizados entre dispositivos ou navegadores.
- Use **Backup** para exportar um JSON e os controles de importação/restauração no rodapé da navegação para recuperar os dados.
- Limpar os dados do site/navegador pode apagar os dados locais. Exporte backups regularmente.
- Como não há autenticação, qualquer pessoa que tenha acesso ao link público verá o mesmo app, mas os dados locais não são enviados ao servidor.

## Escopo v0.1
- Dashboard com indicadores e acompanhamento da preparação Tray.
- Cadastro, edição, conclusão, exclusão, busca e filtros de tarefas.
- Projetos iniciais da operação IVA.
- Planejamento semanal flexível.
- Backup e restauração via JSON.

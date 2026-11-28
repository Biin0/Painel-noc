<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Painel</title>
<style>
:root{--cor-destaque:#2563eb;--cor-site:#050505;--cor-fundo:#151515;--cor-bloco:#0b0b0b;--cor-abas:#151515;--texto-destaque:#fff;--texto-site:#fff;--texto-card:#fff;--texto-bloco:#e5e7eb;--texto-abas:#fff}
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Arial,sans-serif;background:var(--cor-site);color:var(--texto-site);padding:20px;transition:.3s}
.topo{display:flex;justify-content:space-between;align-items:center;margin-bottom:25px;flex-wrap:wrap;gap:15px}
h1{font-size:28px}
.config{position:relative;width:45px}
.btn-config{width:45px;height:45px;border:none;border-radius:12px;background:#151515;color:#fff;cursor:pointer;font-size:20px}
.menu-config{position:absolute;top:55px;left:50%;transform:translateX(-50%);background:#151515;padding:10px;border-radius:12px;display:none;border:1px solid #2a2a2a;z-index:100;width:200px}
.menu-config button{width:100%;padding:10px;border:none;border-radius:8px;background:#202020;color:#fff;cursor:pointer;text-align:left;margin-bottom:6px}
.abas{display:flex;gap:10px;margin-bottom:20px;flex-wrap:wrap}
.aba{padding:12px 20px;border:none;border-radius:10px;cursor:pointer;background:var(--cor-abas);color:var(--texto-abas);font-weight:bold}
.aba.ativa{background:var(--cor-destaque);color:var(--texto-destaque)}
.container{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.card{background:var(--cor-fundo);color:var(--texto-card);padding:20px;border-radius:18px;border:1px solid #1f1f1f}
.subcard{background:var(--cor-bloco);color:var(--texto-bloco);border:1px solid #1f1f1f;border-radius:16px;padding:18px;margin-bottom:20px}
.subtitulo{font-size:18px;margin-bottom:18px;color:#60a5fa}
.subtitulo-roxo{color:#a855f7}
.campo{margin-bottom:15px}
label{display:block;margin-bottom:6px;font-weight:bold}
input{width:100%;padding:12px;border-radius:10px;background:#1a1a1a;color:#fff;border:1px solid #2a2a2a}
input:focus{outline:none;border:1px solid var(--cor-destaque)}
button{padding:12px 18px;border:none;border-radius:10px;cursor:pointer;font-weight:bold}
.salvar{background:var(--cor-destaque);color:var(--texto-destaque)}
.limpar{background:#dc2626;color:#fff;margin-left:10px}
.item{padding:15px;border-radius:14px;margin-bottom:15px;border:1px solid #262626;transition:.3s}
.status-pendente{background:#3a2e00}
.status-lancada{background:#052e16;opacity:.88}
.item-topo{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:10px}
.info-esquerda{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.badge-id{background:#2563eb;color:#fff;padding:8px 12px;border-radius:10px;font-size:14px;font-weight:bold}
.status-box{display:flex;align-items:center;gap:8px;background:#0d0d0d;padding:8px 12px;border-radius:10px;border:1px solid #262626}
.status-box label{margin:0;font-size:14px;cursor:pointer}
.status-box input{width:auto}
textarea{width:100%;height:125px;border-radius:10px;padding:10px;resize:none;background:#090909;color:#fff;margin-top:10px;border:1px solid #202020;font-size:14px}
.acoes{margin-top:10px;display:flex;flex-wrap:wrap;gap:10px}
.btn-copiar{background:var(--cor-destaque);color:var(--texto-destaque)}
.btn-discord{background:#7c3aed;color:#fff}
.btn-excluir{background:#dc2626;color:#fff}
.btn-editar{background:#f59e0b;color:#fff}
.abas-scripts{display:flex;gap:8px;margin-bottom:20px;flex-wrap:wrap}
.aba-script{padding:10px 16px;border:none;border-radius:8px;cursor:pointer;background:var(--cor-abas);color:var(--texto-abas);font-size:14px;font-weight:bold;transition:.3s}
.aba-script:hover{background:#202020}
.aba-script.ativa{background:var(--cor-destaque);color:var(--texto-destaque)}
.script-item{padding:16px;border-radius:12px;margin-bottom:12px;border:1px solid #262626;background:var(--cor-bloco);color:var(--texto-bloco);transition:.3s}
.script-item:hover{border-color:var(--cor-destaque)}
.script-text{font-size:14px;line-height:1.6;margin-bottom:12px;color:var(--texto-bloco)}
.script-btn{width:100%;padding:8px 12px;border:none;border-radius:6px;background:var(--cor-destaque);color:var(--texto-destaque);cursor:pointer;font-weight:600;font-size:13px;transition:.3s;margin-bottom:8px}
.script-btn:hover{background:#1d4ed8}
.script-btn.copiado{background:#16a34a}
.color-picker{display:flex;gap:10px;flex-wrap:wrap;margin-top:10px}
.color-option{width:40px;height:40px;border-radius:8px;border:2px solid transparent;cursor:pointer;transition:.3s;padding:0}
.color-option:hover{border-color:#fff;transform:scale(1.1)}
.color-picker input[type=color]{width:40px;height:40px;padding:2px}
.script-acoes{display:flex;gap:8px;margin-top:8px}
.btn-editar-script,.btn-excluir-script{flex:1;padding:8px 12px;border:none;border-radius:6px;color:#fff;cursor:pointer;font-weight:600;font-size:13px;transition:.3s}
.btn-editar-script{background:#f59e0b}.btn-editar-script:hover{background:#d97706}
.btn-excluir-script{background:#dc2626}.btn-excluir-script:hover{background:#b91c1c}
.radio-group{display:flex;gap:20px;margin-top:10px;flex-wrap:wrap}
.radio-group label{display:flex;align-items:center;gap:8px}
.radio-group input{width:auto}
.input-pesquisa{width:100%;padding:14px 16px;border:1px solid #2a2a2a;border-radius:12px;background:#0a0a0a;color:#fff;font-size:14px;transition:.3s}
.input-pesquisa:focus{outline:none;border-color:var(--cor-destaque);background:#0f0f0f}
.periodo-selector{display:flex;gap:8px;flex-wrap:wrap}
.periodo-label{display:flex;align-items:center;gap:6px;padding:10px 16px;border:1px solid #2a2a2a;border-radius:10px;cursor:pointer;transition:.3s;background:var(--cor-abas);color:var(--texto-abas);margin:0}
.periodo-label:hover{border-color:var(--cor-destaque);background:#0f0f0f}
.periodo-label input{display:none}
.periodo-label span{font-size:13px;font-weight:500}
.gerenciamento-scripts{margin-top:20px}
.gerenciamento-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;padding-bottom:15px;border-bottom:1px solid #2a2a2a;flex-wrap:wrap;gap:10px}
.gerenciamento-header h2{font-size:18px}
.abas-gerenciamento{display:flex;gap:8px}
.aba-gerenciamento{padding:10px 16px;border:none;border-radius:8px;cursor:pointer;background:var(--cor-abas);color:#888;font-weight:600;font-size:13px;transition:.3s}
.aba-gerenciamento:hover{background:#1a1a1a;color:#fff}
.aba-gerenciamento.ativa{background:var(--cor-destaque);color:var(--texto-destaque)}
.conteudo-gerenciamento{animation:fadeIn .3s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(-10px)}to{opacity:1;transform:translateY(0)}}
.input-select,.input-text,.input-textarea{width:100%;padding:12px 14px;border:1px solid #2a2a2a;border-radius:10px;background:#0a0a0a;color:#fff;font-size:14px;transition:.3s}
.input-select:focus,.input-text:focus,.input-textarea:focus{outline:none;border-color:var(--cor-destaque);background:#0f0f0f}
.input-textarea{resize:vertical;min-height:100px;font-family:Arial,sans-serif;line-height:1.5;margin-top:0}
.btn-primario{width:100%;padding:12px 20px;border:none;border-radius:10px;background:var(--cor-destaque);color:var(--texto-destaque);font-weight:600;font-size:14px;cursor:pointer;transition:.3s}
.btn-primario:hover{filter:brightness(.85);transform:translateY(-2px)}
.btn-secundario{padding:10px 16px;border:none;border-radius:8px;background:#3b82f6;color:#fff;font-weight:600;font-size:13px;cursor:pointer;transition:.3s}
.btn-secundario:hover{background:#2563eb}
.btn-danger{padding:10px 16px;border:none;border-radius:8px;background:#dc2626;color:#fff;font-weight:600;font-size:13px;cursor:pointer;transition:.3s}
.btn-danger:hover{background:#b91c1c}
.divider{height:1px;background:#2a2a2a;margin:20px 0}
.input-group{display:flex;gap:10px}
.input-group select{flex:1}
.input-group button{flex-shrink:0}
.contador{background:var(--cor-fundo);padding:15px;border-radius:14px;margin-bottom:20px;border:1px solid #262626;font-weight:bold;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:15px}
.contador-info{display:flex;gap:20px;flex-wrap:wrap}
.btn-limpar-mini{background:#b91c1c;color:#fff;border:none;width:40px;height:40px;border-radius:10px;cursor:pointer;font-size:18px;padding:0}
/* Editor do modelo da O.S. */
.campo-modelo{background:var(--cor-bloco);border:1px solid #262626;border-radius:12px;padding:12px;margin-bottom:10px}
.campo-modelo-topo{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.campo-modelo-topo input{flex:1;min-width:140px}
.campo-modelo-topo select,.campo-modelo-extra select{padding:10px;border-radius:8px;background:#151515;color:#fff;border:1px solid #2a2a2a}
.campo-modelo textarea{height:80px}
.mini-btn{padding:8px 12px;background:#202020;color:#fff;border-radius:8px}
.opcoes-os label{display:flex;align-items:center;gap:8px;font-weight:normal;margin-bottom:4px}
.opcoes-os input{width:auto}
.campo-modelo-extra{display:flex;flex-direction:column;gap:8px;margin-top:10px}
.campo-modelo-extra label{display:flex;align-items:center;gap:8px;font-weight:normal;font-size:13px;margin:0}
.campo-modelo-extra input[type=checkbox]{width:auto}
/* Cores personalizáveis */
.color-option.selecionado{border-color:#fff;box-shadow:0 0 10px rgba(255,255,255,.5)}
.cor-linha{display:flex;gap:10px;align-items:center;margin-top:10px}
.cor-linha input[type=text]{flex:1;font-family:monospace;text-transform:uppercase}
.cor-linha input[type=color]{width:46px;height:42px;padding:2px;flex-shrink:0}
.cor-bloco{padding-bottom:15px;margin-bottom:15px;border-bottom:1px solid #2a2a2a}
/* Tema claro */
.light-mode{--cor-site:#e5e7eb;--cor-fundo:#fff;--cor-bloco:#f3f4f6;--cor-abas:#fff;--texto-site:#111827;--texto-card:#111827;--texto-bloco:#111827;--texto-abas:#000}
.light-mode textarea,.light-mode input{background:#fff;color:#000}
.light-mode .btn-config,.light-mode .menu-config,.light-mode .campo-modelo-topo select,.light-mode .campo-modelo-extra select,.light-mode .mini-btn{background:#fff;color:#000}
.light-mode .menu-config button{background:#f3f4f6;color:#000}
@media(max-width:900px){.container{grid-template-columns:1fr}}
</style>
</head>
<body>

<div id="conteudoPrincipal">

<div class="topo">
<h1>Painel</h1>
<div class="config">
<button class="btn-config" onclick="abrirConfig()">⚙️</button>
<div class="menu-config" id="menuConfig">
<button onclick="trocarTema()">🌙 Alternar Tema</button>
<button onclick="abrirPersonalizacao()">🎨 Personalizar</button>
<button onclick="abrirModelos()">📝 Modelos de texto</button>
</div>
</div>
</div>

<div class="abas">
<button class="aba ativa" onclick="trocarAba('scripts', event)">📋 Scripts de Atendimento</button>
<button class="aba" onclick="trocarAba('os', event)">Ordens de Serviço</button>
<button class="aba" onclick="trocarAba('rota', event)">Rotas Down</button>
<button class="aba" onclick="trocarAba('transferencia', event)">Transferência de Endereço</button>
</div>

<!-- O.S -->
<div id="paginaOS">
<div class="container">

<div class="card">
<h2 id="tituloOS">Nova O.S.</h2>

<div class="subcard">
<h3 class="subtitulo">📋 Dados da O.S.</h3>
<div id="camposOS"></div>
</div>

<div class="subcard">
<h3 class="subtitulo subtitulo-roxo">📢 Dados do Chamado</h3>
<div class="campo"><label>ID Contrato</label><input type="text" id="contrato"></div>
<div class="campo"><label>Código Problema</label><input type="text" id="codigoProblema"></div>
<div class="campo"><label>POP / Bairro</label><input type="text" id="pop"></div>
</div>

<button class="salvar" onclick="salvar('os')">Salvar</button>
<button class="limpar" onclick="limpar('os')">Limpar</button>
<button class="limpar" id="btnCancelarOS" onclick="cancelarEdicao('os')" style="display:none;">Cancelar Edição</button>
</div>

<div class="card">
<h2>Fila de O.S.</h2>
<div class="contador">
<div class="contador-info" id="contadorOS"><span>🟡 Pendentes: 0</span><span>🟢 Lançadas: 0</span></div>
<button class="btn-limpar-mini" onclick="limparLancadas('os')" title="Limpar lançadas">🧹</button>
</div>
<div class="campo"><input type="text" id="pesquisaOS" placeholder="Pesquisar por ID ou texto..." onkeyup="renderizar('os')"></div>
<div id="listaOS"></div>
</div>

</div>
</div>

<!-- ROTAS -->
<div id="paginaRota" style="display:none;">
<div class="container">

<div class="card">
<h2 id="tituloRota">Nova Rota Down</h2>
<div id="camposRota"></div>
<button class="salvar" onclick="salvar('rota')">Salvar</button>
<button class="limpar" onclick="limpar('rota')">Limpar</button>
<button class="limpar" id="btnCancelarRota" onclick="cancelarEdicao('rota')" style="display:none;">Cancelar Edição</button>
</div>

<div class="card">
<h2>Fila de Rotas</h2>
<div class="contador">
<div class="contador-info" id="contadorRotas"><span>🟡 Pendentes: 0</span><span>🟢 Lançadas: 0</span></div>
<button class="btn-limpar-mini" onclick="limparLancadas('rota')" title="Limpar lançadas">🧹</button>
</div>
<div id="listaRotas"></div>
</div>

</div>
</div>

<!-- TRANSFERÊNCIA -->
<div id="paginaTransferencia" style="display:none;">
<div class="container">

<div class="card">
<h2 id="tituloTransferencia">Nova Transferência</h2>
<div class="campo"><label>ID Contrato</label><input type="text" id="tContrato"></div>
<div id="camposTransferencia"></div>
<button class="salvar" onclick="salvar('transferencia')">Salvar</button>
<button class="limpar" onclick="limpar('transferencia')">Limpar</button>
<button class="limpar" id="btnCancelarTransferencia" onclick="cancelarEdicao('transferencia')" style="display:none;">Cancelar Edição</button>
</div>

<div class="card">
<h2>Transferências</h2>
<div class="contador">
<div class="contador-info" id="contadorTransferencias"><span>🟡 Pendentes: 0</span><span>🟢 Lançadas: 0</span></div>
<button class="btn-limpar-mini" onclick="limparLancadas('transferencia')" title="Limpar lançadas">🧹</button>
</div>
<div id="listaTransferencias"></div>
</div>

</div>
</div>

<!-- PERSONALIZAÇÃO -->
<div id="modalPersonalizacao" style="display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.8);z-index:1000;justify-content:center;align-items:center;">
<div class="card" style="max-width:520px;width:92%;max-height:90vh;overflow-y:auto;">
<h2>🎨 Personalização</h2>
<p style="margin:10px 0 18px;font-size:14px;opacity:.8;">Escolha uma cor pronta ou digite o código da cor que quiser (ex.: #B027F5). Você vê o resultado na hora.</p>
<div id="listaCores"></div>
<div class="acoes">
<button class="salvar" onclick="salvarPersonalizacao()">💾 Salvar</button>
<button class="btn-excluir" onclick="restaurarCoresPadrao()">↺ Restaurar padrão</button>
<button class="limpar" style="margin-left:0;" onclick="fecharPersonalizacao()">✖ Fechar</button>
</div>
</div>
</div>

<!-- MODELOS DE TEXTO -->
<div id="modalModelo" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.8);z-index:1000;justify-content:center;align-items:center;">
<div class="card" style="max-width:640px;width:92%;max-height:90vh;overflow-y:auto;">
<h2>📝 Modelos de texto</h2>
<p style="margin:10px 0 15px;font-size:14px;opacity:.8;">Monte os campos do jeito que você usa. O texto copiado segue exatamente essa ordem.</p>

<div class="abas-scripts" id="abasModelo"></div>

<label style="display:flex;align-items:center;gap:8px;font-weight:normal;margin-bottom:15px;">
<input type="checkbox" id="chkMaiusculas" style="width:auto;" onchange="rascunhos[abaModelo].maiusculas=this.checked; atualizarPreviaModelo()">
Escrever os nomes dos campos em MAIÚSCULAS no texto
</label>

<div id="editorModelo"></div>

<div class="acoes" style="margin-top:0;">
<button class="btn-secundario" onclick="adicionarCampoModelo('texto')">➕ Campo de texto</button>
<button class="btn-secundario" onclick="adicionarCampoModelo('opcoes')">➕ Opções de marcar</button>
<button class="btn-secundario" onclick="adicionarCampoModelo('fixo')">➕ Texto fixo</button>
</div>

<div class="divider"></div>

<label>Prévia</label>
<textarea id="previaModelo" readonly style="height:170px;"></textarea>

<div class="acoes">
<button class="salvar" onclick="salvarModelos()">💾 Salvar modelos</button>
<button class="btn-excluir" onclick="restaurarModeloPadrao()">↺ Restaurar padrão desta aba</button>
<button class="limpar" style="margin-left:0;" onclick="fecharModelos()">✖ Fechar</button>
</div>

</div>
</div>

<!-- SCRIPTS DE ATENDIMENTO -->
<div id="paginaScripts" style="display:none;">

<div class="card">
<h2>📋 Scripts de Atendimento</h2>
<div class="campo"><input type="text" id="pesquisaScripts" class="input-pesquisa" placeholder="🔍 Pesquisar scripts..." onkeyup="renderizarScripts()"></div>
<div class="campo" id="seletorPeriodo">
<div class="periodo-selector">
<label class="periodo-label"><input type="radio" name="periodoDia" value="dia" checked onchange="mudarPeriodo(this.value)"><span>🌅 Dia</span></label>
<label class="periodo-label"><input type="radio" name="periodoDia" value="tarde" onchange="mudarPeriodo(this.value)"><span>🌤️ Tarde</span></label>
<label class="periodo-label"><input type="radio" name="periodoDia" value="noite" onchange="mudarPeriodo(this.value)"><span>🌙 Noite</span></label>
</div>
</div>
<div class="abas-scripts" id="abasScripts"></div>
<div id="listaScripts"></div>
</div>

<div class="card gerenciamento-scripts">
<div class="gerenciamento-header">
<h2>✏️ Gerenciar</h2>
<div class="abas-gerenciamento">
<button class="aba-gerenciamento ativa" onclick="mostrarGerenciamento('scripts')" id="btnGerenciarScripts">📝 Scripts</button>
<button class="aba-gerenciamento" onclick="mostrarGerenciamento('categorias')" id="btnGerenciarCategorias">📁 Categorias</button>
</div>
</div>

<div id="gerenciarScripts" class="conteudo-gerenciamento">
<div class="campo"><label>Categoria</label><select id="novaCategoriaScript" class="input-select"></select></div>
<div class="campo"><label>Texto do Script</label><textarea id="novoScriptTexto" class="input-textarea" rows="4" placeholder="Digite o texto do script aqui... (use PERIODO para saudações dinâmicas)"></textarea></div>
<button class="btn-primario" id="btnAddScript" onclick="adicionarScript()">➕ Adicionar Script</button>
</div>

<div id="gerenciarCategorias" class="conteudo-gerenciamento" style="display:none;">
<div class="campo"><label>Nome da Categoria</label><input type="text" id="novaCategoriaNome" class="input-text" placeholder="Ex: Suporte Técnico"></div>
<div class="campo"><label>Ícone (emoji)</label><input type="text" id="novaCategoriaIcone" class="input-text" placeholder="Ex: 🔧" maxlength="2"></div>
<button class="btn-primario" id="btnAddCategoria" onclick="adicionarCategoria()">➕ Adicionar Categoria</button>
<div class="divider"></div>
<div class="campo">
<label>Editar Categoria</label>
<div class="input-group">
<select id="editarCategoriaSelect" class="input-select"><option value="">Selecione uma categoria...</option></select>
<button class="btn-secundario" onclick="carregarCategoriaParaEdicao()">✏️ Editar</button>
</div>
</div>
<div class="campo">
<label>Excluir Categoria</label>
<div class="input-group">
<select id="excluirCategoriaSelect" class="input-select"><option value="">Selecione uma categoria...</option></select>
<button class="btn-danger" onclick="excluirCategoriaSelecionada()">🗑 Excluir</button>
</div>
</div>
</div>
</div>

</div>
</div>

<script>
const $ = id => document.getElementById(id);
const val = id => $(id).value;
const radio = nome => document.querySelector(`input[name="${nome}"]:checked`).value;
const setRadio = (nome, v) => { const r = document.querySelector(`input[name="${nome}"][value="${v}"]`); if(r) r.checked = true; };
const salvarLS = (k, v) => localStorage.setItem(k, JSON.stringify(v));
const escaparHTML = t => String(t ?? "").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");

let ordens = [], rotas = [], transferencias = [];
let editandoOS = null, editandoRota = null, editandoTransferencia = null;
let categoriaScriptAtual = "saudacao";
let periodoDia = "dia";
let personalizacao = {};
let editandoScript = null, editandoCategoria = null;

let categoriasScripts = [
{id:"saudacao", nome:"Saudação", icone:"👋"},
{id:"suporte", nome:"Suporte Técnico", icone:"🔧"},
{id:"visita", nome:"Visita Técnica", icone:"🏠"},
{id:"rota", nome:"Rota / Indisponibilidade", icone:"🛣️"},
{id:"procedimentos", nome:"Procedimentos", icone:"⚙️"},
{id:"fidelidade", nome:"Fidelidade", icone:"🔄"}
];

let scriptsDeAtendimento = {

saudacao: [
"PERIODO, em que posso te ajudar?",
"PERIODO, irei verificar para você, só um momento.",
"PERIODO! Sou do setor de Suporte da Alternativa. Sua localidade estava passando por uma indisponibilidade, Os reparos já foram finalizado e em sistema consta conectado, poderia verificar se normalizou ?"
],

suporte: [
"Poderia me informar se seriam dois aparelhos(FIBRA + ROTEADOR) ou se seria apenas um aparelho(ROTEADOR)?"
],

visita: [
"Nesse caso, seria preciso uma visita técnica para o técnico estar verificando, a visita técnica teria o prazo de 24h uteis com nossos técnicos podendo ir o quanto antes. você me autoriza abrir a ordem de serviço?",
"",
`Preciso que confirme o endereço completo, por gentileza.
Nome da rua:
Número da casa:
Bairro:
Cidade:

Qual o ponto de referência mais próximo da sua casa?

Sua disponibilidade para receber o técnico manhã, tarde ou o dia todo?

*CASO NÃO CONFIRME TODAS AS INFORMAÇÕES ACIMA A ORDEM DE SERVIÇO NÃO SERÁ ABERTA*`,
"",
"Verifiquei em sistema que existe uma ordem de serviço em aberta para o técnico estar indo ao local, mas a empresa dispõe do prazo de 24 horas úteis a partir da data e hora em que foi aberto a ordem de serviço para efetuar esse atendimento. No caso horas úteis conta das 9hrs da manhã até as 18hrs de segunda a sexta. Trabalhamos nos finais de semana, mas com uma equipe reduzida. Nesse caso, somente estar aguardando. Referente ao meu atendimento, ajudo em algo mais?",
"",
`Sua ordem de serviço já se encontra com nossa equipe técnica, é só aguardar. A empresa dispõe do prazo máximo de 24 horas úteis (aproximadamente dois dias e meios, não sendo contabilizados finais de semana e/ou feriados) a partir da data e hora em que foi aberto a ordem de serviço para efetuar esse atendimento, contudo nossa equipe técnica faz o máximo para realizar esse atendimento o mais rápido possível.
Numero do Protocolo de solicitação:`
],

rota: [
"Pedimos desculpas pelo transtorno. No momento estamos com uma aparente indisponibilidade no local, nossa equipe está tomando todas as medidas cabíveis para normalizar a conexão. O prazo para normalização no momento é até o fim do dia, porém não se prenda a este prazo, somente aguardar com o equipamento ligado que a conexão retornará automaticamente após a indisponibilidade. Caso precise de uma nova informação, somente nos enviar uma nova mensagem. Ajudo em algo mais?"
],

procedimentos: [
`Vou realizar alguns procedimentos em sistema
Poderia por gentileza retirar seu roteador da tomada, aguardar de 15s segundos e ligar novamente?
Apôs isso, Verifica se normalizou por gentileza. Assim que verificar me avisa.`,
"",
`Vou realizar algumas atualizações em sistema
Poderia por gentileza retirar seu roteador da tomada, aguardar de 15s segundos e ligar novamente?
Apôs isso, Verifica se normalizou por gentileza. Assim que verificar me avisa.`
],

fidelidade: [
"Obrigado por aguardar, sua fidelidade foi renovada, A partir de 2026, a fidelidade será renovada automaticamente após cada ciclo de 12 meses. Caso deseje cancelar o plano sem pagar a taxa de quebra de contrato, é necessário entrar em contato com até 30 dias de antecedência da renovação e solicitar o cancelamento da fidelidade. Após o término dos 12 meses, você poderá encerrar o contrato sem custos adicionais.",
"",
"Sua fidelidade foi renovada com sucesso! A partir de 2026, a renovação será automática a cada 12 meses. Caso queira cancelar sem multa, entre em contato até 30 dias antes da renovação."
]

};

/* ===== UTILIDADES COMUNS ===== */

function ordenar(arr){
    arr.sort((a,b)=> a.status === b.status ? b.id - a.id : (a.status === "PENDENTE" ? -1 : 1));
}

function contar(arr, idContador){
    const p = arr.filter(x => x.status === "PENDENTE").length;
    const l = arr.filter(x => x.status === "LANÇADA").length;
    $(idContador).innerHTML = `<span>🟡 Pendentes: ${p}</span><span>🟢 Lançadas: ${l}</span>`;
}

function copiarTexto(texto){
    navigator.clipboard.writeText(texto);
    alert("Copiado!");
}

/* ===== PERSONALIZAÇÃO DE CORES ===== */

const CORES = [
    {chave:"corDestaque",  rotulo:"Cor de destaque",    dica:"Botões e abas ativas", padrao:"#2563eb", padraoClaro:"#2563eb",
     presets:["#2563eb","#dc2626","#16a34a","#9333ea","#f59e0b","#0891b2"]},
    {chave:"corFundoSite", rotulo:"Fundo do site",      dica:"O fundo atrás de tudo", padrao:"#050505", padraoClaro:"#e5e7eb",
     presets:["#050505","#0f172a","#1a1033","#0b1f17","#1f1111"]},
    {chave:"corFundo",     rotulo:"Fundo dos cards",    dica:"Os painéis grandes", padrao:"#151515", padraoClaro:"#ffffff",
     presets:["#151515","#1a1a2e","#16213e","#0f0f23"]},
    {chave:"corBloco",     rotulo:"Blocos internos",    dica:"Scripts, formulário da O.S. e áreas de edição", padrao:"#0b0b0b", padraoClaro:"#f3f4f6",
     presets:["#0b0b0b","#111827","#1e1b2e","#0f1f1a"]},
    {chave:"corAbas",      rotulo:"Abas e categorias",  dica:"Botões das abas e das categorias de scripts", padrao:"#151515", padraoClaro:"#ffffff",
     presets:["#151515","#1e293b","#2a1f3d","#1f2937"]}
];

const PADROES = Object.fromEntries(CORES.map(c => [c.chave, c.padrao]));
const VARS_COR = {corDestaque:"--cor-destaque", corFundoSite:"--cor-site", corFundo:"--cor-fundo", corBloco:"--cor-bloco", corAbas:"--cor-abas"};
const VARS_TEXTO = {corDestaque:"--texto-destaque", corFundoSite:"--texto-site", corFundo:"--texto-card", corBloco:"--texto-bloco", corAbas:"--texto-abas"};

let personalizacaoOriginal = {};

// Aceita "#B027F5", "B027F5" e "#B2F"; devolve "#b027f5" ou null se for inválido
function normalizarHex(t){
    t = String(t || "").trim().replace(/^#/, "");
    if(/^[0-9a-f]{3}$/i.test(t)) t = t.split("").map(c => c + c).join("");
    return /^[0-9a-f]{6}$/i.test(t) ? "#" + t.toLowerCase() : null;
}

// Escolhe texto claro ou escuro conforme o brilho da cor, para não ficar ilegível
function textoPara(hex){
    const n = parseInt(hex.slice(1), 16);
    const brilho = (((n >> 16) & 255) * 299 + ((n >> 8) & 255) * 587 + (n & 255) * 114) / 1000;
    return brilho > 150 ? "#111827" : "#ffffff";
}

// Cor personalizada de verdade (null = usar o padrão do tema atual, claro ou escuro)
function corCustom(chave){
    const v = normalizarHex(personalizacao[chave]);
    return v && v !== PADROES[chave] ? v : null;
}

function aplicarPersonalizacao(){
    const st = document.body.style;
    Object.keys(VARS_COR).forEach(k=>{
        const c = corCustom(k);
        if(c){
            st.setProperty(VARS_COR[k], c);
            st.setProperty(VARS_TEXTO[k], textoPara(c));
        }else{
            st.removeProperty(VARS_COR[k]);
            st.removeProperty(VARS_TEXTO[k]);
        }
    });
}

function corAtual(c){
    return corCustom(c.chave) || (document.body.classList.contains("light-mode") ? c.padraoClaro : c.padrao);
}

function renderizarCores(){
    $("listaCores").innerHTML = CORES.map(c=>`
        <div class="campo cor-bloco" data-cor="${c.chave}">
            <label>${c.rotulo}</label>
            <small style="opacity:.7;display:block;margin-bottom:6px;">${c.dica}</small>
            <div class="color-picker" style="margin-top:0;">
                ${c.presets.map(p=>`<button class="color-option" data-hex="${p}" title="${p}" onclick="escolherCor('${c.chave}','${p}')" style="background:${p};box-shadow:inset 0 0 0 1px #444;"></button>`).join("")}
            </div>
            <div class="cor-linha">
                <input type="color" data-picker oninput="escolherCor('${c.chave}', this.value)" title="Escolher no seletor">
                <input type="text" data-hex-input maxlength="7" placeholder="#B027F5" oninput="digitarCor('${c.chave}', this)">
                <button class="mini-btn" onclick="resetarCor('${c.chave}')">↺ Padrão</button>
            </div>
        </div>
    `).join("");

    CORES.forEach(c => sincronizarCor(c.chave));
}

function sincronizarCor(chave, manterTexto){
    const c = CORES.find(x => x.chave === chave);
    const atual = corAtual(c);
    const bloco = document.querySelector(`[data-cor="${chave}"]`);
    if(!bloco) return;

    bloco.querySelector("[data-picker]").value = atual;
    if(!manterTexto){
        const campo = bloco.querySelector("[data-hex-input]");
        campo.value = atual.toUpperCase();
        campo.style.borderColor = "";
    }
    bloco.querySelectorAll(".color-option").forEach(b => b.classList.toggle("selecionado", b.dataset.hex === atual));
}

function escolherCor(chave, valor){
    personalizacao[chave] = normalizarHex(valor);
    aplicarPersonalizacao();
    sincronizarCor(chave);
}

function digitarCor(chave, campo){
    const hex = normalizarHex(campo.value);
    campo.style.borderColor = (hex || campo.value.trim() === "") ? "" : "#dc2626";
    if(!hex) return;
    personalizacao[chave] = hex;
    aplicarPersonalizacao();
    sincronizarCor(chave, true);
}

function resetarCor(chave){
    delete personalizacao[chave];
    aplicarPersonalizacao();
    sincronizarCor(chave);
}

function restaurarCoresPadrao(){
    if(!confirm("Voltar todas as cores para o padrão? (só vale depois de salvar)")) return;
    personalizacao = {};
    aplicarPersonalizacao();
    CORES.forEach(c => sincronizarCor(c.chave));
}

function abrirPersonalizacao(){
    personalizacaoOriginal = {...personalizacao};
    renderizarCores();
    $("menuConfig").style.display = "none";
    $("modalPersonalizacao").style.display = "flex";
}

// Fechar sem salvar desfaz a prévia
function fecharPersonalizacao(){
    personalizacao = {...personalizacaoOriginal};
    aplicarPersonalizacao();
    $("modalPersonalizacao").style.display = "none";
}

function salvarPersonalizacao(){
    const salvar = {};
    Object.keys(VARS_COR).forEach(k => { const c = corCustom(k); if(c) salvar[k] = c; });
    personalizacao = salvar;
    salvarLS("personalizacao", personalizacao);
    alert("Personalização salva!");
    $("modalPersonalizacao").style.display = "none";
}

/* ===== CONFIG / TEMA / ABAS ===== */

function abrirConfig(){
    const m = $("menuConfig");
    m.style.display = m.style.display === "block" ? "none" : "block";
}

function trocarTema(){
    document.body.classList.toggle("light-mode");
    localStorage.setItem("tema", document.body.classList.contains("light-mode") ? "light" : "dark");
}

if(localStorage.getItem("tema") === "light") document.body.classList.add("light-mode");

function trocarAba(tipo, event){
    $("paginaOS").style.display = tipo === "os" ? "block" : "none";
    $("paginaRota").style.display = tipo === "rota" ? "block" : "none";
    $("paginaTransferencia").style.display = tipo === "transferencia" ? "block" : "none";
    $("paginaScripts").style.display = tipo === "scripts" ? "block" : "none";
    document.querySelectorAll(".aba").forEach(b => b.classList.remove("ativa"));
    event.target.classList.add("ativa");
}

/* ===== MODELOS PERSONALIZÁVEIS: O.S., ROTAS DOWN E TRANSFERÊNCIAS ===== */

const clonar = o => JSON.parse(JSON.stringify(o));

/*
  Tipos de campo:
  - texto : caixa de texto            -> "Nome: valor"
  - opcoes: caixas de marcar/escolher -> estilo "lista" (uma por linha), "linha" (mesma linha) ou "valor" (só a marcada)
  - fixo  : texto que aparece sempre, sem preencher nada
  Opcionais: prefixo, semRotulo (não escreve o nome do campo), mesmaLinha (junta na linha anterior), unica (só uma opção)
*/
const MODELOS_PADRAO = {
    os: { maiusculas:false, campos:[
        {id:"problema", tipo:"texto", rotulo:"Problema do Cliente"},
        {id:"disp",     tipo:"texto", rotulo:"Disp."},
        {id:"ref",      tipo:"texto", rotulo:"Ref."},
        {id:"ultima",   tipo:"texto", rotulo:"Última O.S."},
        {id:"whatsapp", tipo:"texto", rotulo:"Contato WhatsApp"}
    ]},
    rota: { maiusculas:true, campos:[
        {id:"cabecalho", tipo:"fixo",  texto:"ROTA DOWN"},
        {id:"cidade",    tipo:"texto", rotulo:"Cidade"},
        {id:"rua",       tipo:"texto", rotulo:"Nome da Rua"},
        {id:"bairro",    tipo:"texto", rotulo:"Bairro"},
        {id:"vlan",      tipo:"texto", rotulo:"VLAN"},
        {id:"queda",     tipo:"texto", rotulo:"Hora da Queda"},
        {id:"clienteid", tipo:"texto", rotulo:"Cliente ID", protegido:true},
        {id:"tipo",      tipo:"opcoes", rotulo:"Tipo de Cliente", opcoes:["LOS","UTP"], unica:true, estilo:"valor", semRotulo:true}
    ]},
    transferencia: { maiusculas:true, campos:[
        {id:"tipo",           tipo:"opcoes", rotulo:"Tipo", opcoes:["FTTH","UTP"], unica:true, estilo:"valor", semRotulo:true, prefixo:"TRANSFERÊNCIA DE ENDEREÇO -> "},
        {id:"enderecoAntigo", tipo:"texto",  rotulo:"Endereço Antigo"},
        {id:"enderecoNovo",   tipo:"texto",  rotulo:"Endereço Novo"},
        {id:"data",           tipo:"texto",  rotulo:"Data"},
        {id:"periodo",        tipo:"opcoes", rotulo:"Período", opcoes:["INTEGRAL","MANHÃ","TARDE"], unica:true, estilo:"linha"},
        {id:"cabo",           tipo:"opcoes", rotulo:"Cabo Reaproveitado", opcoes:["NÃO","SIM"], unica:true, estilo:"linha"},
        {id:"onu",            tipo:"opcoes", rotulo:"Já Possui ONU", opcoes:["SIM","NÃO"], padrao:"NÃO", unica:true, estilo:"linha", semDoisPontos:true},
        {id:"valor",          tipo:"texto",  rotulo:"Valor a ser Pago", prefixo:"R$ "},
        {id:"pagamento",      tipo:"opcoes", rotulo:"Forma de Pagamento", opcoes:["PIX","À VISTA","CARTÃO"], unica:true, estilo:"linha", semRotulo:true, mesmaLinha:true},
        {id:"info",           tipo:"fixo",   texto:"INFORMAÇÕES ADICIONAIS: - Cliente ciente dos valores a serem pagos. - Para a ativação do serviço somente o titular deverá receber a equipe sendo necessário apresentar aos técnicos documento original do RG e CPF do titular. - Para velocidade acima de 100 MB, é necessário possuir equipamentos adequados para fazer teste de velocidade: Ou roteador Ac 2.4/5.8ghz, com Porta Wan 10/100/1000, e Porta Lan 10/100/1000 e ainda celular/tablet/pc/notebook com Wi-Fi 5,8 Ghz."}
    ]}
};

const CFG = {
    os: {
        nome:"O.S.", icone:"📋", ls:"ordens", lsModelo:"modeloOS",
        campos:"camposOS", titulo:"tituloOS", novo:"Nova O.S.", editar:"Editar O.S.", cancelar:"btnCancelarOS",
        lista:"listaOS", contador:"contadorOS", lancada:"O.S. LANÇADA",
        extras:[{chave:"contrato", id:"contrato"}, {chave:"codigoProblema", id:"codigoProblema"}, {chave:"pop", id:"pop", maiusculas:true}],
        badge: x => x.contrato
    },
    rota: {
        nome:"Rotas Down", icone:"🛣️", ls:"rotas", lsModelo:"modeloRota",
        campos:"camposRota", titulo:"tituloRota", novo:"Nova Rota Down", editar:"Editar Rota Down", cancelar:"btnCancelarRota",
        lista:"listaRotas", contador:"contadorRotas", lancada:"LANÇADA",
        extras:[],
        badge: x => valorCampo(x, {id:"clienteid"})
    },
    transferencia: {
        nome:"Transferência", icone:"🏠", ls:"transferencias", lsModelo:"modeloTransferencia",
        campos:"camposTransferencia", titulo:"tituloTransferencia", novo:"Nova Transferência", editar:"Editar Transferência", cancelar:"btnCancelarTransferencia",
        lista:"listaTransferencias", contador:"contadorTransferencias", lancada:"LANÇADA",
        extras:[{chave:"contrato", id:"tContrato"}],
        badge: x => x.contrato
    }
};

let modelos = {os:null, rota:null, transferencia:null};
const editando = {os:null, rota:null, transferencia:null};

function dados(tipo){
    return tipo === "os" ? ordens : tipo === "rota" ? rotas : transferencias;
}

function definirDados(tipo, arr){
    if(tipo === "os") ordens = arr;
    else if(tipo === "rota") rotas = arr;
    else transferencias = arr;
}

// Aceita o formato antigo (só a lista de campos) e o novo ({campos, maiusculas})
function carregarModelos(){
    Object.keys(CFG).forEach(t=>{
        const m = clonar(MODELOS_PADRAO[t]);
        try{
            const s = localStorage.getItem(CFG[t].lsModelo);
            if(s){
                const j = JSON.parse(s);
                if(Array.isArray(j) && j.length){
                    m.campos = j;
                }else if(j && Array.isArray(j.campos) && j.campos.length){
                    m.campos = j.campos;
                    m.maiusculas = !!j.maiusculas;
                }
            }
        }catch(e){}
        modelos[t] = m;
    });
}

// Lê o valor de um campo, aceitando também itens antigos (x.cidade, x.periodo...)
function valorCampo(item, campo){
    const v = (item.valores && item.valores[campo.id] !== undefined) ? item.valores[campo.id] : item[campo.id];
    if(campo.tipo === "opcoes") return Array.isArray(v) ? v : (v ? [v] : []);
    return v || "";
}

function valoresDe(tipo, item){
    const v = {};
    modelos[tipo].campos.filter(c => c.tipo !== "fixo").forEach(c => v[c.id] = valorCampo(item, c));
    return v;
}

function gerarTexto(tipo, item, modelo){
    const m = modelo || modelos[tipo];
    const linhas = [];

    m.campos.forEach(c=>{
        let parte;

        if(c.tipo === "fixo"){
            parte = c.texto || "";
        }else{
            const v = valorCampo(item, c);
            const prefixo = c.prefixo || "";
            const nome = m.maiusculas ? (c.rotulo || "").toUpperCase() : (c.rotulo || "");
            const cab = c.semRotulo ? "" : nome + (c.semDoisPontos ? "" : ":");

            if(c.tipo === "opcoes"){
                if(c.estilo === "valor"){
                    parte = (cab ? cab + " " : "") + prefixo + v.join(", ");
                }else{
                    const marcas = (c.opcoes || []).map(o => `(${v.includes(o) ? "X" : " "}) ${o}`);
                    parte = [cab, ...marcas].filter(Boolean).join(c.estilo === "linha" ? " " : "\n");
                }
            }else{
                parte = (cab ? cab + " " : "") + prefixo + v;
            }
        }

        if(c.mesmaLinha && linhas.length) linhas[linhas.length - 1] += " " + parte;
        else linhas.push(parte);
    });

    return linhas.join("\n");
}

function gerarAvisoDiscord(os){
    return `${os.contrato} - ${os.codigoProblema} - ${os.pop}`;
}

/* ----- Formulários dinâmicos ----- */

function renderizarFormulario(tipo, valores){
    valores = valores || {};

    $(CFG[tipo].campos).innerHTML = modelos[tipo].campos.filter(c => c.tipo !== "fixo").map(c=>{
        if(c.tipo === "opcoes"){
            const lista = c.opcoes || [];
            let marcados = Array.isArray(valores[c.id]) ? valores[c.id] : (valores[c.id] ? [valores[c.id]] : []);
            if(c.unica && !marcados.length && lista.length) marcados = [lista.includes(c.padrao) ? c.padrao : lista[0]];

            const horizontal = c.unica || (c.estilo && c.estilo !== "lista");

            return `<div class="campo">
                <label>${escaparHTML(c.rotulo)}</label>
                <div class="opcoes-os${horizontal ? " radio-group" : ""}" data-campo="${c.id}">
                ${lista.map(o=>`<label><input type="${c.unica ? "radio" : "checkbox"}" name="r_${tipo}_${c.id}" value="${escaparHTML(o)}" ${marcados.includes(o) ? "checked" : ""}> ${escaparHTML(o)}</label>`).join("")}
                </div>
            </div>`;
        }

        return `<div class="campo">
            <label>${escaparHTML(c.rotulo)}</label>
            <input type="text" data-campo="${c.id}" placeholder="${escaparHTML((c.prefixo || "").trim())}" value="${escaparHTML(valores[c.id])}">
        </div>`;
    }).join("");
}

function lerValores(tipo){
    const raiz = "#" + CFG[tipo].campos;
    const valores = {};

    modelos[tipo].campos.filter(c => c.tipo !== "fixo").forEach(c=>{
        if(c.tipo === "opcoes"){
            const box = document.querySelector(`${raiz} .opcoes-os[data-campo="${c.id}"]`);
            valores[c.id] = box ? [...box.querySelectorAll("input:checked")].map(i => i.value) : [];
        }else{
            const inp = document.querySelector(`${raiz} input[type="text"][data-campo="${c.id}"]`);
            valores[c.id] = inp ? inp.value : "";
        }
    });

    return valores;
}

/* ----- Fila (salvar, editar, status, copiar...) ----- */

function itemHTML(tipo, x){
    const cfg = CFG[tipo];
    const cl = x.status === "PENDENTE" ? "status-pendente" : x.status === "LANÇADA" ? "status-lancada" : "";
    const extra = tipo === "os"
        ? `<button class="btn-discord" onclick="copiarChamadoOS(${x.id})">📢 Copiar Chamado</button>` : "";

    return `
    <div class="item ${cl}">
        <div class="item-topo"><div class="info-esquerda">
            <div class="badge-id">#${escaparHTML(cfg.badge(x)) || "SEM ID"}</div>
            <div class="status-box"><input type="checkbox" ${x.status === "PENDENTE" ? "checked" : ""} onclick="alterarStatus('${tipo}', ${x.id}, 'PENDENTE')"><label>PENDENTE</label></div>
            <div class="status-box"><input type="checkbox" ${x.status === "LANÇADA" ? "checked" : ""} onclick="alterarStatus('${tipo}', ${x.id}, 'LANÇADA')"><label>${cfg.lancada}</label></div>
        </div></div>
        <textarea readonly>${escaparHTML(gerarTexto(tipo, x))}</textarea>
        <div class="acoes">
            <button class="btn-copiar" onclick="copiar('${tipo}', ${x.id})">📋 Copiar${tipo === "os" ? " O.S." : ""}</button>
            ${extra}
            <button class="btn-editar" onclick="editar('${tipo}', ${x.id})">✏️ Editar</button>
            <button class="btn-excluir" onclick="excluir('${tipo}', ${x.id})">🗑 Excluir</button>
        </div>
    </div>`;
}

function renderizar(tipo){
    const cfg = CFG[tipo];
    let arr = dados(tipo);

    if(tipo === "os"){
        const pesquisa = val("pesquisaOS").toLowerCase().trim();
        const somenteNumero = /^\d+$/.test(pesquisa);
        arr = arr.filter(os=>{
            if(somenteNumero) return String(os.contrato || "").toLowerCase() === pesquisa;
            return (gerarTexto("os", os) + " " + (os.pop || "")).toLowerCase().includes(pesquisa);
        });
    }

    $(cfg.lista).innerHTML = arr.map(x => itemHTML(tipo, x)).join("");
    contar(arr, cfg.contador);
}

function salvar(tipo){
    const cfg = CFG[tipo];
    const novo = {valores: lerValores(tipo)};

    cfg.extras.forEach(e=>{
        const v = val(e.id);
        novo[e.chave] = e.maiusculas ? v.toUpperCase() : v;
    });

    let arr = dados(tipo);

    if(editando[tipo]){
        arr = arr.map(x => x.id === editando[tipo] ? {...x, ...novo} : x);
    }else{
        arr.unshift({id: Date.now(), ...novo, status: "PENDENTE"});
    }

    definirDados(tipo, arr);
    salvarLS(cfg.ls, arr);
    limpar(tipo);
    renderizar(tipo);
}

function limpar(tipo){
    const cfg = CFG[tipo];
    renderizarFormulario(tipo, {});
    cfg.extras.forEach(e => $(e.id).value = "");
    editando[tipo] = null;
    $(cfg.titulo).textContent = cfg.novo;
    $(cfg.cancelar).style.display = "none";
}

function cancelarEdicao(tipo){ limpar(tipo); }

function editar(tipo, id){
    const cfg = CFG[tipo];
    const x = dados(tipo).find(i => i.id === id);
    if(!x) return;

    renderizarFormulario(tipo, valoresDe(tipo, x));
    cfg.extras.forEach(e => $(e.id).value = x[e.chave] || "");

    editando[tipo] = id;
    $(cfg.titulo).textContent = cfg.editar;
    $(cfg.cancelar).style.display = "inline-block";
    window.scrollTo({top:0, behavior:'smooth'});
}

function alterarStatus(tipo, id, status){
    const arr = dados(tipo);
    arr.forEach(x => { if(x.id === id) x.status = status; });
    ordenar(arr);
    salvarLS(CFG[tipo].ls, arr);
    renderizar(tipo);
}

function limparLancadas(tipo){
    if(!confirm("Deseja remover todos os itens lançados?")) return;
    const arr = dados(tipo).filter(x => x.status !== "LANÇADA");
    definirDados(tipo, arr);
    salvarLS(CFG[tipo].ls, arr);
    renderizar(tipo);
}

function copiar(tipo, id){
    const x = dados(tipo).find(i => i.id === id);
    if(x) copiarTexto(gerarTexto(tipo, x));
}

function copiarChamadoOS(id){
    const os = ordens.find(o => o.id === id);
    if(os) copiarTexto(gerarAvisoDiscord(os));
}

function excluir(tipo, id){
    const arr = dados(tipo).filter(x => x.id !== id);
    definirDados(tipo, arr);
    salvarLS(CFG[tipo].ls, arr);
    renderizar(tipo);
}

/* ----- Editor dos modelos ----- */

let rascunhos = {};
let abaModelo = "os";

function camposValidos(m){
    return m.campos.filter(c => c.protegido || (c.tipo === "fixo" ? (c.texto || "").trim() : (c.rotulo || "").trim()));
}

function abrirModelos(){
    rascunhos = {};
    Object.keys(CFG).forEach(t => rascunhos[t] = clonar(modelos[t]));

    // abre já na aba em que a pessoa está
    abaModelo = $("paginaRota").style.display === "block" ? "rota"
              : $("paginaTransferencia").style.display === "block" ? "transferencia" : "os";

    renderizarEditorModelo();
    $("menuConfig").style.display = "none";
    $("modalModelo").style.display = "flex";
}

function fecharModelos(){ $("modalModelo").style.display = "none"; }

function trocarAbaModelo(t){
    abaModelo = t;
    renderizarEditorModelo();
}

function renderizarEditorModelo(){
    const m = rascunhos[abaModelo];

    $("abasModelo").innerHTML = Object.keys(CFG).map(t =>
        `<button class="aba-script ${t === abaModelo ? "ativa" : ""}" onclick="trocarAbaModelo('${t}')">${CFG[t].icone} ${CFG[t].nome}</button>`
    ).join("");

    $("chkMaiusculas").checked = !!m.maiusculas;
    $("editorModelo").innerHTML = m.campos.map((c, i) => campoEditorHTML(c, i)).join("");
    atualizarPreviaModelo();
}

function campoEditorHTML(c, i){
    const ehFixo = c.tipo === "fixo";
    const ehOpcoes = c.tipo === "opcoes";

    const nome = ehFixo
        ? `<strong style="flex:1;">📄 Texto fixo</strong>`
        : `<input type="text" value="${escaparHTML(c.rotulo)}" placeholder="Nome do campo" oninput="editarCampo(${i}, 'rotulo', this.value)">`;

    const tipoSel = c.protegido ? "" : `
        <select onchange="mudarTipoCampo(${i}, this.value)">
            <option value="texto" ${c.tipo === "texto" ? "selected" : ""}>Texto livre</option>
            <option value="opcoes" ${ehOpcoes ? "selected" : ""}>Opções de marcar</option>
            <option value="fixo" ${ehFixo ? "selected" : ""}>Texto fixo</option>
        </select>`;

    const remover = c.protegido ? "" : `<button class="mini-btn" onclick="removerCampoModelo(${i})" title="Remover">🗑</button>`;

    let corpo = "";
    let extras = "";

    if(ehFixo){
        corpo += `<textarea style="height:90px;" placeholder="Texto que sempre aparece" oninput="editarCampo(${i}, 'texto', this.value)">${escaparHTML(c.texto || "")}</textarea>`;
    }else{
        if(ehOpcoes){
            corpo += `<textarea placeholder="Uma opção por linha" oninput="editarOpcoes(${i}, this.value)">${escaparHTML((c.opcoes || []).join("\n"))}</textarea>`;

            extras += `<select onchange="editarCampo(${i}, 'estilo', this.value, true)">
                <option value="lista" ${(c.estilo || "lista") === "lista" ? "selected" : ""}>No texto: uma opção por linha, com ( )</option>
                <option value="linha" ${c.estilo === "linha" ? "selected" : ""}>No texto: todas na mesma linha, com ( )</option>
                <option value="valor" ${c.estilo === "valor" ? "selected" : ""}>No texto: só a opção marcada</option>
            </select>`;
            extras += `<label><input type="checkbox" ${c.unica ? "checked" : ""} onchange="editarCampo(${i}, 'unica', this.checked)"> Só pode marcar uma opção (a primeira já vem marcada)</label>`;
        }

        if(!ehOpcoes || c.estilo === "valor"){
            extras += `<input type="text" value="${escaparHTML(c.prefixo || "")}" placeholder="Texto antes do valor (ex.: R$ )" oninput="editarCampo(${i}, 'prefixo', this.value)">`;
        }

        extras += `<label><input type="checkbox" ${c.semRotulo ? "checked" : ""} onchange="editarCampo(${i}, 'semRotulo', this.checked)"> Não escrever o nome do campo no texto</label>`;
    }

    if(i > 0){
        extras += `<label><input type="checkbox" ${c.mesmaLinha ? "checked" : ""} onchange="editarCampo(${i}, 'mesmaLinha', this.checked)"> Escrever na mesma linha do campo de cima</label>`;
    }

    if(extras) corpo += `<div class="campo-modelo-extra">${extras}</div>`;
    if(c.protegido) corpo += `<small style="opacity:.7;display:block;margin-top:8px;">🔒 Este campo aparece na etiqueta #ID da fila e não pode ser removido.</small>`;

    return `<div class="campo-modelo">
        <div class="campo-modelo-topo">
            ${nome}
            ${tipoSel}
            <button class="mini-btn" onclick="moverCampoModelo(${i}, -1)" title="Subir">⬆</button>
            <button class="mini-btn" onclick="moverCampoModelo(${i}, 1)" title="Descer">⬇</button>
            ${remover}
        </div>
        ${corpo}
    </div>`;
}

function atualizarPreviaModelo(){
    const m = rascunhos[abaModelo];
    const campos = camposValidos(m);
    const exemplo = {valores:{}};

    campos.forEach(c=>{
        if(c.tipo === "opcoes" && c.unica && c.opcoes && c.opcoes.length) exemplo.valores[c.id] = [c.opcoes.includes(c.padrao) ? c.padrao : c.opcoes[0]];
    });

    $("previaModelo").value = gerarTexto(abaModelo, exemplo, {...m, campos});
}

function editarCampo(i, prop, valor, redesenhar){
    rascunhos[abaModelo].campos[i][prop] = valor;
    if(redesenhar) renderizarEditorModelo();
    else atualizarPreviaModelo();
}

function editarOpcoes(i, texto){
    rascunhos[abaModelo].campos[i].opcoes = texto.split("\n").map(o => o.trim()).filter(Boolean);
    atualizarPreviaModelo();
}

function mudarTipoCampo(i, tipo){
    const c = rascunhos[abaModelo].campos[i];
    c.tipo = tipo;
    if(tipo === "opcoes" && !c.opcoes) c.opcoes = ["Opção 1", "Opção 2"];
    if(tipo !== "fixo" && c.rotulo === undefined) c.rotulo = "Novo campo";
    if(tipo === "fixo" && c.texto === undefined) c.texto = "";
    renderizarEditorModelo();
}

function adicionarCampoModelo(tipo){
    const c = {id: "c" + Date.now() + Math.floor(Math.random() * 1000), tipo};
    if(tipo !== "fixo") c.rotulo = "Novo campo";
    if(tipo === "opcoes") c.opcoes = ["Opção 1", "Opção 2"];
    if(tipo === "fixo") c.texto = "";
    rascunhos[abaModelo].campos.push(c);
    renderizarEditorModelo();
}

function removerCampoModelo(i){
    rascunhos[abaModelo].campos.splice(i, 1);
    renderizarEditorModelo();
}

function moverCampoModelo(i, direcao){
    const campos = rascunhos[abaModelo].campos;
    const j = i + direcao;
    if(j < 0 || j >= campos.length) return;
    [campos[i], campos[j]] = [campos[j], campos[i]];
    renderizarEditorModelo();
}

function restaurarModeloPadrao(){
    if(!confirm(`Voltar o modelo de "${CFG[abaModelo].nome}" para o padrão? (só vale depois de salvar)`)) return;
    rascunhos[abaModelo] = clonar(MODELOS_PADRAO[abaModelo]);
    renderizarEditorModelo();
}

function salvarModelos(){
    for(const t of Object.keys(CFG)){
        if(!camposValidos(rascunhos[t]).length){
            alert(`O modelo de "${CFG[t].nome}" precisa ter pelo menos um campo.`);
            abaModelo = t;
            renderizarEditorModelo();
            return;
        }
    }

    Object.keys(CFG).forEach(t=>{
        const m = rascunhos[t];
        modelos[t] = {
            maiusculas: !!m.maiusculas,
            campos: clonar(camposValidos(m)).map(c => {
                if(c.tipo === "fixo") return c;
                return {...c, rotulo: (c.rotulo || "").trim() || "ID"};
            })
        };
        salvarLS(CFG[t].lsModelo, modelos[t]);
        limpar(t);
        renderizar(t);
    });

    fecharModelos();
}

/* ===== SCRIPTS DE ATENDIMENTO ===== */

function detectarPeriodoAutomatico(){
    const h = new Date().getHours();
    if(h >= 5 && h < 12) return "dia";
    if(h >= 12 && h < 18) return "tarde";
    return "noite";
}

function mudarPeriodo(valor){
    const mapa = {dia:"Bom dia", tarde:"Boa tarde", noite:"Boa noite"};
    periodoDia = mapa[valor] || valor;
    renderizarScripts();
}

function inicializarPeriodoAutomatico(){
    const p = detectarPeriodoAutomatico();
    setRadio("periodoDia", p);
    mudarPeriodo(p);
}

function trocarCategoriaScript(categoria){
    categoriaScriptAtual = categoria;
    renderizarAbasScripts();
    renderizarScripts();
}

function mostrarGerenciamento(tipo){
    const s = tipo === "scripts";
    $("gerenciarScripts").style.display = s ? "block" : "none";
    $("gerenciarCategorias").style.display = s ? "none" : "block";
    $("btnGerenciarScripts").classList.toggle("ativa", s);
    $("btnGerenciarCategorias").classList.toggle("ativa", !s);
}

function copiarScript(index, btn){
    const scripts = scriptsDeAtendimento[categoriaScriptAtual] || [];
    navigator.clipboard.writeText((scripts[index] || "").replace("PERIODO", periodoDia));

    const original = btn.textContent;
    btn.textContent = "Copiado ✔";
    btn.classList.add("copiado");
    setTimeout(()=>{
        btn.textContent = original;
        btn.classList.remove("copiado");
    }, 2000);
}

function renderizarAbasScripts(){
    const abas = $("abasScripts");
    if(!abas) return;

    abas.innerHTML = categoriasScripts.map(cat => `
        <button class="aba-script ${categoriaScriptAtual === cat.id ? 'ativa' : ''}" onclick="trocarCategoriaScript('${cat.id}')">${cat.icone} ${escaparHTML(cat.nome)}</button>
    `).join("");

    const opcoes = categoriasScripts.map(cat => `<option value="${cat.id}">${cat.icone} ${escaparHTML(cat.nome)}</option>`).join("");
    const vazio = `<option value="">Selecione uma categoria...</option>`;

    $("novaCategoriaScript").innerHTML = opcoes;
    $("editarCategoriaSelect").innerHTML = vazio + opcoes;
    $("excluirCategoriaSelect").innerHTML = vazio + opcoes;
}

function renderizarScripts(){
    const lista = $("listaScripts");
    if(!lista) return;

    const pesquisa = val("pesquisaScripts").toLowerCase().trim();
    const scripts = scriptsDeAtendimento[categoriaScriptAtual] || [];
    let html = "";

    // o índice (i) é sempre o da lista original, mesmo com a busca ativa
    scripts.forEach((script, i)=>{
        const texto = script.replace("PERIODO", periodoDia);

        if(texto.trim() === ""){
            if(!pesquisa) html += `<div class="script-item" style="padding:8px;"><hr style="border-color:#262626;"></div>`;
            return;
        }

        if(!texto.toLowerCase().includes(pesquisa)) return;

        html += `
        <div class="script-item">
            <div class="script-text">${escaparHTML(texto).replace(/\n/g, "<br>")}</div>
            <button class="script-btn" onclick="copiarScript(${i}, this)">📋 Copiar Script</button>
            <div class="script-acoes">
                <button class="btn-editar-script" onclick="editarScript(${i})">✏️ Editar</button>
                <button class="btn-excluir-script" onclick="excluirScript(${i})">🗑 Excluir</button>
            </div>
        </div>`;
    });

    lista.innerHTML = html || "<p style='text-align:center; color:#666; padding:20px;'>Nenhum script encontrado.</p>";
}

function adicionarScript(){
    const categoria = val("novaCategoriaScript");
    const texto = val("novoScriptTexto").trim();

    if(!texto){ alert("Por favor, digite o texto do script."); return; }
    if(!categoria){ alert("Por favor, selecione uma categoria."); return; }

    if(editandoScript !== null){
        scriptsDeAtendimento[categoria][editandoScript] = texto;
        editandoScript = null;
        $("btnAddScript").textContent = "➕ Adicionar Script";
    }else{
        scriptsDeAtendimento[categoria].push(texto);
    }

    salvarLS("scriptsDeAtendimento", scriptsDeAtendimento);
    $("novoScriptTexto").value = "";
    renderizarScripts();
}

function editarScript(index){
    $("novaCategoriaScript").value = categoriaScriptAtual;
    $("novoScriptTexto").value = scriptsDeAtendimento[categoriaScriptAtual][index];
    editandoScript = index;
    $("btnAddScript").textContent = "💾 Salvar Alterações";
    mostrarGerenciamento("scripts");
    window.scrollTo({top:document.body.scrollHeight, behavior:'smooth'});
}

function excluirScript(index){
    if(!confirm("Tem certeza que deseja excluir este script?")) return;
    scriptsDeAtendimento[categoriaScriptAtual].splice(index, 1);
    salvarLS("scriptsDeAtendimento", scriptsDeAtendimento);
    renderizarScripts();
}

function adicionarCategoria(){
    const nome = val("novaCategoriaNome").trim();
    const icone = val("novaCategoriaIcone").trim() || "📋";

    if(!nome){ alert("Por favor, digite o nome da categoria."); return; }

    const id = nome.toLowerCase().replace(/\s+/g, "-").replace(/[^a-z0-9-]/g, "") || ("cat" + Date.now());

    if(categoriasScripts.find(c => c.id === id && c.id !== editandoCategoria)){
        alert("Já existe uma categoria com este nome.");
        return;
    }

    if(editandoCategoria !== null){
        const cat = categoriasScripts.find(c => c.id === editandoCategoria);
        if(cat){
            const antigo = cat.id;
            cat.nome = nome;
            cat.icone = icone;
            cat.id = id;
            if(antigo !== id){
                scriptsDeAtendimento[id] = scriptsDeAtendimento[antigo] || [];
                delete scriptsDeAtendimento[antigo];
                if(categoriaScriptAtual === antigo) categoriaScriptAtual = id;
            }
        }
        editandoCategoria = null;
        $("btnAddCategoria").textContent = "➕ Adicionar Categoria";
    }else{
        categoriasScripts.push({id, nome, icone});
        scriptsDeAtendimento[id] = [];
    }

    salvarLS("categoriasScripts", categoriasScripts);
    salvarLS("scriptsDeAtendimento", scriptsDeAtendimento);

    $("novaCategoriaNome").value = "";
    $("novaCategoriaIcone").value = "";

    renderizarAbasScripts();
    renderizarScripts();
}

function carregarCategoriaParaEdicao(){
    const id = val("editarCategoriaSelect");
    if(!id){ alert("Por favor, selecione uma categoria para editar."); return; }

    const cat = categoriasScripts.find(c => c.id === id);
    if(!cat) return;

    $("novaCategoriaNome").value = cat.nome;
    $("novaCategoriaIcone").value = cat.icone;
    editandoCategoria = id;
    $("btnAddCategoria").textContent = "💾 Salvar Alterações";
    window.scrollTo({top:document.body.scrollHeight, behavior:'smooth'});
}

function excluirCategoriaSelecionada(){
    const id = val("excluirCategoriaSelect");
    if(!id){ alert("Por favor, selecione uma categoria para excluir."); return; }

    if(!confirm("Tem certeza que deseja excluir esta categoria e todos os scripts dela?")) return;

    categoriasScripts = categoriasScripts.filter(c => c.id !== id);
    delete scriptsDeAtendimento[id];

    if(categoriaScriptAtual === id) categoriaScriptAtual = categoriasScripts[0]?.id || "";

    salvarLS("categoriasScripts", categoriasScripts);
    salvarLS("scriptsDeAtendimento", scriptsDeAtendimento);

    renderizarAbasScripts();
    renderizarScripts();
}

/* ===== CARREGAR DADOS SALVOS ===== */

// Migração das chaves antigas (com UID) para as chaves globais
["ordens","rotas","transferencias","categoriasScripts","scriptsDeAtendimento","personalizacao"].forEach(nome=>{
    if(localStorage.getItem(nome)) return;
    for(let i = 0; i < localStorage.length; i++){
        const k = localStorage.key(i);
        if(k.startsWith(nome + "_")){
            localStorage.setItem(nome, localStorage.getItem(k));
            break;
        }
    }
});

function lerLS(chave, padrao){
    try{
        const s = localStorage.getItem(chave);
        return s ? JSON.parse(s) : padrao;
    }catch(e){
        return padrao;
    }
}

ordens = lerLS("ordens", ordens);
rotas = lerLS("rotas", rotas);
transferencias = lerLS("transferencias", transferencias);
categoriasScripts = lerLS("categoriasScripts", categoriasScripts);
scriptsDeAtendimento = lerLS("scriptsDeAtendimento", scriptsDeAtendimento);
personalizacao = lerLS("personalizacao", personalizacao);

carregarModelos();
aplicarPersonalizacao();

trocarAba('scripts', {target: document.querySelector('.aba.ativa')});

document.addEventListener('DOMContentLoaded', function(){
    Object.keys(CFG).forEach(t => { renderizarFormulario(t, {}); renderizar(t); });
    renderizarAbasScripts();
    renderizarScripts();
    inicializarPeriodoAutomatico();
});
</script>

</body>
</html>

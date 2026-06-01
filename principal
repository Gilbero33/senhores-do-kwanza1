import streamlit as st
import random
import datetime

# Configuração Inicial da Página do Jogo
st.set_page_config(page_title="Os Senhores do Kwanza", page_icon="⚓", layout="centered")

st.title("⚓ Os Senhores do Kwanza")
st.caption("Um RPG de Estratégia e Navegação na História de Angola (Séc. XVII)")

# 1. INICIALIZAÇÃO DO ESTADO DO JOGO (Base de Dados da Sessão)
if "jogador" not in st.session_state:
    st.session_state.jogador = {
        "nome": "",
        "classe": "",
        "zimbo": 100,
        "prestigio": 10,
        "tripulacao": 20,
        "local_atual": "Ilha de Luanda",
        "historico": ["A tua jornada começou nas águas do Atlântico."]
    }

# 2. TELA DE CRIAÇÃO DE PERSONAGEM
if st.session_state.jogador["nome"] == "":
    st.header("👤 Cria o teu Navegador")
    nome = st.text_input("Qual é o teu nome, jovem capitão?").strip()
    classe = st.selectbox("Escolha a tua origem social:", ["Pescador da Ilha", "Comerciante do Ndongo", "Guerreiro de Matamba"])
    
    if st.button("Iniciar Viagem pelo Kwanza"):
        if nome:
            st.session_state.jogador["nome"] = nome
            st.session_state.jogador["classe"] = classe
            if classe == "Comerciante do Ndongo":
                st.session_state.jogador["zimbo"] += 50
            elif classe == "Guerreiro de Matamba":
                st.session_state.jogador["prestigio"] += 15
            st.rerun()
        else:
            st.warning("Por favor, introduz o teu nome para assumir o leme.")

# 3. INTERFACE PRINCIPAL DO JOGO (PAINEL DE BORDO)
else:
    jg = st.session_state.jogador
    
    # Barra de Estado (Status Bar)
    col1, col2, col3, col4 = st.columns(4)
    col1.metric("👤 Capitão", jg["nome"])
    col2.metric("🐚 Moeda (Zimbo)", f"{jg['zimbo']} u")
    col3.metric("👑 Prestígio", jg["prestigio"])
    col4.metric("⛵ Tripulação", f"{jg['tripulacao']} homens")
    
    st.markdown(f"📍 **Localização Atual:** {jg['local_atual']}")
    st.divider()

    # MENU DE AÇÕES
    opcao = st.radio("O que desejas fazer no porto?", ["Navegar pelo Rio Kwanza", "Visitar o Mercado", "Pedir Audiência com a Rainha Njinga", "Ver Diário de Bordo"])

    # --- AÇÃO 1: NAVEGAÇÃO E EVENTOS ALEATÓRIOS ---
    if opcao == "Navegar pelo Rio Kwanza":
        st.subheader("🚣 Explorando as Correntes do Rio")
        destino = st.selectbox("Escolha o próximo destino fluvial:", ["Muxima", "Dondo", "Massangano"])
        
        if st.button(f"Zarpar em direção a {destino}"):
            jg["local_atual"] = destino
            evento = random.choice(["tempestade", "mercadores", "kianda", "piratas"])
            
            if evento == "tempestade":
                perda = random.randint(2, 5)
                jg["tripulacao"] -= perda
                jg["historico"].append(f"Enfrentaste uma tempestade a caminho de {destino}. Perdeste {perda} marinheiros.")
                st.error(f"⚠️ Uma forte tempestade atingiu o barco! Perdeste {perda} homens da tripulação.")
                
            elif evento == "mercadores":
                ganho = random.randint(20, 40)
                jg["zimbo"] += ganho
                jg["historico"].append(f"Fizeste trocas lucrativas de sal e ráfia em {destino}. Ganhaste {ganho} zimbos.")
                st.success(f"💰 Encontraste mercadores locais! Lucraste {ganho} zimbos na troca de ráfia.")
                
            elif evento == "kianda":
                jg["prestigio"] += 10
                jg["historico"].append(f"Oferecestes sal às águas e recebeste a bênção da Kianda em {destino}.")
                st.info("🧜‍♀️ Uma calmaria mística envolveu o barco. A Kianda abençoou a tua viagem (+10 Prestígio).")
                
            elif evento == "piratas":
                if jg["prestigio"] > 20:
                    st.warning("⚔️ Piratas tentaram cercar-te, mas o teu Prestígio fez com que recuassem!")
                    jg["historico"].append(f"Evitaste um combate com piratas em {destino} devido à tua reputação.")
                else:
                    jg["zimbo"] -= 30
                    st.error("⚔️ Foste emboscado por saqueadores nas margens! Perdeste 30 zimbos para reparar o barco.")
                    jg["historico"].append(f"Foste atacado por piratas em {destino}. Prejuízo de 30 zimbos.")
            st.rerun()

    # --- AÇÃO 2: MERCADO ---
    elif opcao == "Visitar o Mercado":
        st.subheader("🛒 Mercado da Costa")
        st.write("Troca os teus zimbos por provisões e reforços para a viagem.")
        
        col_m1, col_m2 = st.columns(2)
        with col_m1:
            if st.button("Contratar 5 Marinheiros (Preço: 20 Zimbos)"):
                if jg["zimbo"] >= 20:
                    jg["zimbo"] -= 20
                    jg["tripulacao"] += 5
                    st.success("Novos homens subiram a bordo!")
                    st.rerun()
                else: st.error("Não tens zimbos suficientes.")
                    
        with col_m2:
            if st.button("Comprar Ráfia Rara (Preço: 40 Zimbos)"):
                if jg["zimbo"] >= 40:
                    jg["zimbo"] -= 40
                    jg["prestigio"] += 5
                    st.success("Ráfia guardada no porão. A tua influência cresceu!")
                    st.rerun()
                else: st.error("Não tens zimbos suficientes.")

    # --- AÇÃO 3: DIPLOMACIA ---
    elif opcao == "Pedir Audiência com a Rainha Njinga":
        st.subheader("📜 Corte Real")
        if jg["prestigio"] < 25:
            st.warning("🔒 Os guardas reais travaram a tua entrada. O teu Prestígio ainda é muito baixo (Mínimo necessário: 25).")
            st.write("Dica: Navegue mais pelo rio e faça trocas comerciais bem-sucedidas para ganhar fama.")
        else:
            st.success("👑 A Rainha Njinga Mbandi recebeu-te no palácio de Matamba!")
            st.write("Ela precisa de uma frota de confiança para transportar mensagens secretas até ao Manikongo.")
            if st.button("Aceitar a Missão Real"):
                jg["zimbo"] += 100
                jg["prestigio"] += 30
                jg["historico"].append("Tornaste-te um Emissário Oficial da Rainha Njinga.")
                st.balloons()
                st.success("Missão Aceite! Recebeste 100 zimbos de fundos reais e o título de Emissário Oficial!")
                st.rerun()

    # --- AÇÃO 4: HISTÓRICO ---
    elif opcao == "Ver Diário de Bordo":
        st.subheader("📜 As Crónicas de " + jg["nome"])
        for registo in reversed(jg["historico"]):
            st.write(f"• {registo}")
            
    # Botão para Reiniciar o Jogo
    st.sidebar.divider()
    if st.sidebar.button("Reiniciar Aventura"):
        st.session_state.clear()
        st.rerun()

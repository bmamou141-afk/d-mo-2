{\rtf1\ansi\ansicpg1252\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 import streamlit as st\
import pandas as pd\
import plotly.express as px\
import plotly.graph_objects as go\
\
# 1. CONFIGURATION DE LA PAGE\
st.set_page_config(\
    page_title="ImmoSphere 360 - Dashboard",\
    page_icon="\uc0\u55356 \u57314 ",\
    layout="wide"\
)\
\
# 2. STYLE VISUEL (Look SaaS)\
st.markdown("""\
    <style>\
    .main \{ background-color: #f8f9fa; \}\
    .stMetric \{ \
        background-color: #ffffff; \
        padding: 20px; \
        border-radius: 10px; \
        box-shadow: 0 2px 4px rgba(0,0,0,0.05); \
    \}\
    .blocker-card \{ \
        background-color: #ffe5e5; \
        padding: 15px; \
        border-left: 5px solid #ff4b4b; \
        border-radius: 5px; \
        margin-bottom: 10px; \
    \}\
    </style>\
    """, unsafe_allow_html=True)\
\
# 3. DONN\'c9ES DE LA D\'c9MO\
agents = ["Marc Antoine", "Sophie Lucas", "Julie Verne", "Thomas Cook"]\
data_ca = \{"P\'e9riode": ["J+30", "J+60", "J+90"], "CA Projet\'e9 (\'80)": [125000, 185000, 240000]\}\
dossiers = [\
    \{"Bien": "Appartement Haussmannien", "Agent": "Sophie Lucas", "Score": 85, "Statut": "Compromis", "Bloqueur": "Pr\'e9-\'e9tat dat\'e9"\},\
    \{"Bien": "Villa contemporaine", "Agent": "Marc Antoine", "Score": 40, "Statut": "Offre", "Bloqueur": "Tracfin incomplet"\},\
    \{"Bien": "Studio Hyper-centre", "Agent": "Julie Verne", "Score": 100, "Statut": "Acte Authentique", "Bloqueur": "Aucun"\}\
]\
\
# 4. NAVIGATION\
st.sidebar.title("\uc0\u55356 \u57314  ImmoSphere 360")\
menu = st.sidebar.radio("MENU", ["Tableau de Bord", "Suivi Dossiers", "Livre Blanc"])\
\
# --- PAGE 1 : DASHBOARD ---\
if menu == "Tableau de Bord":\
    st.title("\uc0\u55357 \u56960  Pilotage de l'Agence")\
    c1, c2, c3, c4 = st.columns(4)\
    c1.metric("CA du Mois", "45 200 \'80", "+12%")\
    c2.metric("Mandats Rentr\'e9s", "14", "+3")\
    c3.metric("D\'e9lai Moyen", "42 jours", "-5j")\
    c4.metric("Conformit\'e9", "98%", "OK")\
\
    st.subheader("\uc0\u55357 \u56520  Projection de Tr\'e9sorerie")\
    fig = px.area(data_ca, x="P\'e9riode", y="CA Projet\'e9 (\'80)", markers=True)\
    st.plotly_chart(fig, use_container_width=True)\
\
# --- PAGE 2 : DOSSIERS ---\
elif menu == "Suivi Dossiers":\
    st.title("\uc0\u55357 \u56514  Scoring & Anti-Blocage")\
    for d in dossiers:\
        with st.expander(f"\{d['Bien']\} (\{d['Agent']\})"):\
            col_a, col_b = st.columns([1, 2])\
            with col_a:\
                fig_score = go.Figure(go.Indicator(\
                    mode = "gauge+number", value = d['Score'],\
                    gauge = \{'axis': \{'range': [0, 100]\}, 'bar': \{'color': "#007bff"\}\}\
                ))\
                fig_score.update_layout(height=200, margin=dict(l=10, r=10, t=10, b=10))\
                st.plotly_chart(fig_score, use_container_width=True)\
            with col_b:\
                st.write("**Statut :**", d['Statut'])\
                if d['Score'] < 100:\
                    st.markdown(f"<div class='blocker-card'>\uc0\u9888 \u65039  <b>BLOQUEUR :</b> \{d['Bloqueur']\}</div>", unsafe_allow_html=True)\
                    st.button(f"Relancer pour \{d['Bien']\}", key=d['Bien'])\
\
# --- PAGE 3 : LIVRE BLANC ---\
elif menu == "Livre Blanc":\
    st.title("\uc0\u55357 \u56516  G\'e9n\'e9rateur de Transparence")\
    choix = st.selectbox("Choisir un dossier", [d['Bien'] for d in dossiers])\
    if st.button("G\'e9n\'e9rer le Livre Blanc"):\
        st.success(f"Livre Blanc pr\'eat pour \{choix\} !")\
        st.download_button("T\'e9l\'e9charger le rapport", "Donn\'e9es PDF", file_name="Rapport.pdf")}
* OPTIMIZACIÓN DEL SISTEMA HÍBRIDO SOLAR–BIOGÁS
* Caso: PTAR Canoas (Soacha, Colombia)

PARAMETERS
    Hs          "Horas solares pico anuales [h/año]" /1644/
    PR          "Performance ratio del sistema FV [-]" /0.8/
    CF_BG       "Factor de planta del sistema de biogás [-]" /0.8/
    Areq        "Área requerida por cada kWp instalado [m2/kWp]" /8/
    Adisp       "Área disponible para instalación FV [m2]" /288300/
    Epot_BG     "Energía máxima generable con biogás [kWh/año]" /68000000/
    Dtot        "Demanda eléctrica total anual [kWh/año]" /110000000/;

VARIABLES
    P_PV        "Potencia instalada del sistema solar [kWp]"
    P_BG        "Potencia instalada del sistema de biogás [kW]"
    Z           "Energía total anual generada [kWh/año]"
    Autosuf     "Porcentaje de autosuficiencia energética [%]";

POSITIVE VARIABLES P_PV, P_BG;

EQUATIONS
    Obj         "Función objetivo: maximizar energía total generada"
    Area        "Restricción de área disponible para paneles solares"
    Biogas      "Restricción del potencial energético del biogás"
    LimitesPV   "Límite máximo de potencia fotovoltaica"
    LimitesBG   "Límite máximo de potencia por biogás";

Obj..        Z =E= P_PV*Hs*PR + P_BG*CF_BG*8760;
Area..       P_PV*Areq =L= Adisp;
Biogas..     P_BG*CF_BG*8760 =L= Epot_BG;
LimitesPV..  P_PV =L= 36000;
LimitesBG..  P_BG =L= 9700;

MODEL HIBRIDO /ALL/;
SOLVE HIBRIDO USING LP MAXIMIZING Z;

Autosuf.L = (Z.L / Dtot) * 100;

DISPLAY P_PV.L, P_BG.L, Z.L, Autosuf.L;


```mermaid
graph TD
    AI[Arquitectura de Información (AI) como Disciplina]

    subgraph Definición Esencial
        AI --- DE[Disciplina que conecta Negocio con Datos e Información]
        DE --- DP[Propósito Principal: Resolver gestión no uniforme y dispersa de la información, generando valor]
        DE --- DO[Transformar organizaciones de App-Driven a Data-Driven]
        DE --- VA[Valor Agregado: Crecimiento rentable e inteligente, reducción de costos, gestión proactiva del riesgo]
    end

    subgraph Dominios de Datos que Cubre
        AI --- DD[Dominios de Datos que Cubre]
        DD --- DMt[Metadatos]
        DD --- DMd[Datos Maestros]
        DD --- DOp[Datos Operacionales]
        DD --- DU[Datos No Estructurados / Multiestructurados]
        DD --- DAn[Datos Analíticos]
    end

    subgraph Participación en Ciclo Virtuoso
        AI --- PCV[Participación en Ciclo Virtuoso de Valor del Negocio]
        PCV --- CN[1. Comprensión del Negocio y Requerimientos]
        PCV --- MDT[2. Diseño de Modelos de Datos (Transaccional)]
        PCV --- PD[3. Persistencia de Datos Operacionales]
        PCV --- FSA[4. Formulación de Estrategias Analíticas (BI-BA)]
        PCV --- RN[5. Retroalimentación al Negocio]
    end

    subgraph Niveles de Modelado
        AI --- NM[Niveles de Modelado]
        NM --- NC[Conceptual (Alto nivel de abstracción)]
        NM --- NL[Lógico (Mayor detalle, entidades, relaciones)]
        NM --- NF[Físico (Implementación, infraestructura, aprovisionamiento)]
    end

    subgraph Elemento Transversal
        AI --- GD[Gobierno de Datos]
        GD --- OG[Organiza la casa, define políticas, estándares]
        GD --- RR[Define roles y responsabilidades]
    end

    subgraph Contexto y Motivadores
        AI --- CM[Contexto y Motivadores]
        CM --- FE[Fuerzas Externas: Volumen, Variedad, Velocidad]
        CM --- RI[Retos Internos: Exactitud, Calidad, Integración, TCO]
        CM --- NEA[Necesidad AI Empresarial: Crecimiento, Eficiencia, Riesgo]
    end

    subgraph Relación con Otras Arquitecturas
        AI --- ROA[Relación con Otras Arquitecturas]
        ROA --- AN[Arquitectura de Negocio (Guía, input)]
        ROA --- AAI[Arquitectura de Aplicaciones e Integraciones (Guiada por AI en Data-Driven)]
        ROA --- AInf[Arquitectura de Infraestructura (Guiada por AI en Data-Driven)]
        ROA --- AE[Arquitectura Empresarial / de Soluciones (AI es un dominio)]
        ROA --- AT[Arquitecturas de Transición / Objetivo (AI aplica a sus estados)]
    end

```
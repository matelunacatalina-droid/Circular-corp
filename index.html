import React, { useState, useEffect } from "react";

const DECKS = {
  estrategias: {
    label: "Estrategias +",
    color: "#E8A020",
    bg: "#FFF8E7",
    border: "#E8A020",
    icon: "＋",
    iconColor: "#5CB85C",
    cards: [
      { title: "PANELES SOLARES", desc: "Puedes adquirir paneles solares para el servicio eléctrico de tu empresa", price: 200, pts: "+2" },
      { title: "ECODISEÑO EMPAQUES", desc: "Puedes diseñar y emplear empaques con impacto ambiental reducido al mínimo", price: 300, pts: "+3" },
      { title: "USO DE MATERIAL RECICLADO", desc: "Puedes invertir en implementar el uso de material reciclado y sus respectivos costos materiales", price: 250, pts: "+1" },
      { title: "PROVEEDOR LOCAL", desc: "Cambias tus proveedores internacionales por pymes locales para reducir la huella de carbono del transporte.", price: 300, pts: "+2" },
      { title: "LOGÍSTICA INVERSA", desc: "Implementas un sistema donde tus clientes devuelven los envases vacíos a cambio de un descuento.", price: 250, pts: "+2" },
      { title: "MANTENIMIENTO PREVENTIVO", desc: "Creas un taller técnico para reparar tus productos dañados en vez de reemplazarlos (Alargar la vida útil).", price: 150, pts: "+1" },
      { title: "SUBPRODUCTO ÚTIL (Simbiosis Industrial)", desc: "Los desechos orgánicos de tu producción ahora se los vendes a otra empresa para que haga compost.", price: 350, pts: "+3" },
      { title: "TECHO VERDE", desc: "Instalas áreas verdes sobre el techo de tu empresa para reducir temperatura y contaminación.", price: 200, pts: "+2" },
      { title: "ILUMINACIÓN LED", desc: "Cambias toda la iluminación de tu empresa por luces LED de bajo consumo.", price: 100, pts: "+1" },
      { title: "PROGRAMA DE RECICLAJE INTERNO", desc: "Implementas puntos limpios y separación de residuos dentro de la empresa.", price: 180, pts: "+2" },
      { title: "FLOTA ELÉCTRICA", desc: "Reemplazas vehículos de transporte contaminantes por transporte eléctrico.", price: 400, pts: "+3" },
      { title: "COMPOSTAJE INDUSTRIAL", desc: "Los residuos orgánicos de la empresa ahora se transforman en compost.", price: 220, pts: "+2" },
      { title: "CERTIFICACIÓN AMBIENTAL", desc: "Tu empresa obtiene una certificación ecológica internacional.", price: 300, pts: "+3" },
      { title: "CAPACITACIÓN ECOLÓGICA", desc: "Capacitas a tus trabajadores sobre sustentabilidad y economía circular.", price: 120, pts: "+1" },
      { title: "REPARACIÓN Y REVENTA", desc: "Tu empresa comienza a reparar productos usados para venderlos nuevamente.", price: 250, pts: "+3" },
      { title: "ENERGÍA EÓLICA", desc: "Inviertes en mini turbinas eólicas para alimentar parte de tu empresa.", price: 350, pts: "+3" },
      { title: "HUERTO EMPRESARIAL", desc: "Creas un huerto dentro de la empresa para abastecer parte del casino de trabajadores.", price: 170, pts: "+2" },
      { title: "ENVASES RECARGABLES", desc: "Tus clientes ahora pueden rellenar sus envases en vez de comprar nuevos.", price: 280, pts: "+3" },
      { title: "SENSOR DE ENERGÍA", desc: "Implementas sensores automáticos para reducir el gasto eléctrico innecesario.", price: 130, pts: "+1" },
      { title: "RECOLECCIÓN DE AGUA LLUVIA", desc: "Instalas sistemas para almacenar agua de lluvia y reutilizarla para el mantenimiento de pastos y vegetación.", price: 260, pts: "+2" },
      { title: "PROGRAMA \"CERO PAPEL\"", desc: "Toda la documentación de la empresa pasa a formato digital.", price: 100, pts: "+1" },
      { title: "ÁREA DE REPARACIÓN", desc: "Tus clientes pueden reparar productos antiguos en vez de desecharlos.", price: 240, pts: "+2" },
      { title: "FILTROS ANTICONTAMINACIÓN", desc: "Instalas filtros industriales para disminuir emisiones al aire.", price: 320, pts: "+3" },
      { title: "PROGRAMA DE REFORESTACIÓN", desc: "Tu empresa financia la plantación de árboles para compensar parte de su huella de carbono.", price: 300, pts: "+3" },
    ],
  },
  situaciones: {
    label: "Situaciones −",
    color: "#2BA8C8",
    bg: "#E8F7FC",
    border: "#2BA8C8",
    icon: "−",
    iconColor: "#5CB85C",
    cards: [
      { title: "INSPECCIÓN", desc: "El jugador con menos puntos de sustentabilidad debe pasar un turno en la cárcel", effect: "Penalización al líder negativo" },
      { title: "MULTA POR GREENWASHING", desc: "Tu publicidad decía que eras 100% ecológico, pero se descubrió que era falso.", effect: "−2 Puntos Verdes, −200 Plata" },
      { title: "DUMPING DE RESIDUO", desc: "Se denuncia que tu empresa acumula basura en un vertedero ilegal.", effect: "Vas directo a la Cárcel Ambiental por 1 turno" },
      { title: "CORTE DE ENERGÍA GENERAL", desc: "Apagón masivo en la zona industrial. Los jugadores que NO posean la tarjeta de \"Paneles Solares\" pierden su próximo turno de producción.", effect: "Pierden turno sin Paneles Solares" },
      { title: "CRISIS DE MATERIAS PRIMAS", desc: "La escasez mundial de recursos sube los costos económicos.", effect: "Todos pagan 100 Plata por propiedad sin paneles solares o ecodiseño" },
      { title: "DEMANDA AMBIENTAL", desc: "Organizaciones ecológicas demandan a tu empresa por contaminación.", effect: "−2 Puntos Verdes, −200 Plata" },
      { title: "INCENDIO INDUSTRIAL", desc: "Una falla por exceso de residuos provoca un incendio menor.", effect: "Pierdes 250 Plata" },
      { title: "DENUNCIA CIUDADANA", desc: "Vecinos denuncian malos olores y contaminación de tu empresa.", effect: "−2 Puntos Verdes" },
      { title: "FUGA QUÍMICA", desc: "Una falla en producción genera contaminación ambiental.", effect: "Paga 250 Plata y pierde 2 Puntos Verdes" },
      { title: "SOBREPRODUCCIÓN", desc: "Fabricaste más productos de los necesarios y generaste desperdicio.", effect: "−1 Punto Verde" },
      { title: "REDES SOCIALES TE CANCELAN", desc: "Se viraliza una práctica poco sustentable de tu empresa.", effect: "−3 Puntos Verdes" },
      { title: "AUMENTO DEL COMBUSTIBLE", desc: "Sube el precio del petróleo y el transporte contaminante se vuelve más caro.", effect: "Sin Flota Eléctrica pagan 150 Plata" },
      { title: "RESIDUOS TÓXICOS", desc: "Se descubre mal manejo de residuos peligrosos en tu empresa.", effect: "Pierdes 2 turnos resolviendo el problema" },
      { title: "SEQUÍA", desc: "La escasez de agua afecta a empresas sin reutilización hídrica.", effect: "Sin Sistema de Agua pierden 200 Plata" },
      { title: "AUDITORÍA AMBIENTAL", desc: "El gobierno revisa tus procesos.", effect: "Si tienes menos de 5 Puntos Verdes, pagas 200 Plata" },
      { title: "MAQUINARIA INEFICIENTE", desc: "Tus máquinas consumen demasiada energía.", effect: "Paga 150 Plata extra" },
      { title: "EXCESO DE EMISIONES", desc: "Tu empresa supera el límite permitido de emisiones contaminantes.", effect: "−2 Puntos Verdes, −150 Plata" },
      { title: "COLAPSO DEL VERTEDERO", desc: "El vertedero donde eliminabas residuos colapsa.", effect: "Paga 200 Plata para resolver la emergencia" },
      { title: "FILTRACIÓN A PRENSA", desc: "Se filtran documentos internos sobre malas prácticas ambientales.", effect: "−3 Puntos Verdes" },
      { title: "CONTAMINACIÓN ACÚSTICA", desc: "Vecinos reclaman por exceso de ruido industrial.", effect: "−1 Punto Verde" },
      { title: "SOBRECONSUMO ELÉCTRICO", desc: "Tu empresa desperdicia demasiada energía durante el mes.", effect: "−100 Plata, −1 Punto Verde" },
      { title: "PÉRDIDA DE CLIENTES", desc: "Consumidores prefieren empresas más sustentables que la tuya.", effect: "−250 Plata" },
      { title: "FALLA EN TRATAMIENTO DE AGUA", desc: "Tus sistemas de limpieza fallan y contaminas accidentalmente.", effect: "−2 Puntos Verdes" },
      { title: "PLAGA EN BODEGA", desc: "Mala gestión de residuos atrae plagas a tu empresa.", effect: "−120 Plata" },
    ],
  },
  decisiones: {
    label: "Decisiones ?",
    color: "#5CB85C",
    bg: "#F0FAF0",
    border: "#5CB85C",
    icon: "?",
    iconColor: "#2D7A2D",
    cards: [
      { title: "EL DILEMA DEL PLÁSTICO", desc: "Tienes que elegir el envase de tu nuevo producto.", optA: "Plástico común de un solo uso. Ahorras 150 Plata, −1 Punto Verde", optB: "Bioplástico compostable. Pagas 100 Plata, +2 Puntos Verdes" },
      { title: "LA MAQUINARIA OBSOLETA", desc: "Una de tus máquinas principales está fallando y contamina el doble.", optA: "Reparar con repuestos baratos. Pagas 50 Plata, −1 Punto Verde", optB: "Upgrade tecnológico circular. Pagas 250 Plata, +3 Puntos Verdes" },
      { title: "EL DILEMA FINALES DE RECURSOS", desc: "Quedan pocos turnos y tu balance financiero está en riesgo.", optA: "Comprar materiales reciclados de dudosa calidad. Ganas 200 Plata (riesgo de cárcel)", optB: "Mantenerte limpio. Pierdes 100 Plata en auditorías, +3 Puntos Verdes" },
      { title: "EL TRANSPORTE BARATO", desc: "Debes distribuir productos a otra ciudad.", optA: "Camiones antiguos a diésel. Ganas 200 Plata, −2 Puntos Verdes", optB: "Transporte eléctrico compartido. Pagas 100 Plata, +2 Puntos Verdes" },
      { title: "LA MODA RÁPIDA", desc: "Tu empresa puede producir ropa barata usando materiales desechables.", optA: "Producción masiva. +300 Plata, −2 Puntos Verdes", optB: "Moda circular. −100 Plata, +3 Puntos Verdes" },
      { title: "EL CLIENTE EXIGENTE", desc: "Un cliente gigante te ofrece un contrato millonario con transporte muy contaminante.", optA: "Aceptas el contrato. +400 Plata, −3 Puntos Verdes", optB: "Rechazas hasta encontrar transporte eléctrico. Sin plata, +2 Puntos Verdes" },
      { title: "INVERSIÓN EXTRANJERA", desc: "Una empresa quiere invertir en tu fábrica, pero usando recursos contaminantes.", optA: "Aceptar. +400 Plata, −3 Puntos Verdes", optB: "Rechazar. Sin ganancias, +2 Puntos Verdes" },
      { title: "PRODUCTOS DEFECTUOSOS", desc: "Una línea de productos salió fallada.", optA: "Botarlos. −50 Plata, −2 Puntos Verdes", optB: "Reparar y reutilizar. −200 Plata, +3 Puntos Verdes" },
      { title: "EL CONTRATO DEL GOBIERNO", desc: "Puedes participar en una licitación ecológica.", optA: "No invertir. Nada cambia, 0 puntos", optB: "Modernizas tu empresa. −250 Plata, +4 Puntos Verdes" },
      { title: "MANO DE OBRA BARATA", desc: "Encuentras una fábrica externa con producción muy barata, pero altamente contaminante.", optA: "Aceptas el trato. +350 Plata, −3 Puntos Verdes", optB: "Proveedores sustentables. −100 Plata, +2 Puntos Verdes" },
      { title: "EL VERTEDERO ILEGAL", desc: "Puedes deshacerte de residuos industriales pagando mucho menos.", optA: "Ocultar residuos ilegalmente. Ahorras 200 Plata, −3 Puntos Verdes", optB: "Tratamiento ecológico certificado. −150 Plata, +2 Puntos Verdes" },
      { title: "PUBLICIDAD ENGAÑOSA", desc: "Tu equipo de marketing quiere exagerar qué tan ecológica es tu empresa.", optA: "Greenwashing. +250 Plata, −2 Puntos Verdes", optB: "Publicidad honesta. Sin dinero extra, +2 Puntos Verdes" },
      { title: "DEFORESTACIÓN EXPRESS", desc: "Talar bosque cercano aceleraría tu producción.", optA: "Expandir rápidamente. +400 Plata, −4 Puntos Verdes", optB: "Buscar alternativa ecológica. −150 Plata, +3 Puntos Verdes" },
      { title: "PRODUCTOS DE BAJA CALIDAD", desc: "Puedes fabricar productos baratos que duren poco y obliguen al cliente a comprar otra vez.", optA: "Obsolescencia programada. +300 Plata, −3 Puntos Verdes", optB: "Productos duraderos. −100 Plata, +3 Puntos Verdes" },
      { title: "COMBUSTIBLE CONTAMINANTE", desc: "Puedes ahorrar mucho usando combustible barato y contaminante.", optA: "Ahorro inmediato. +200 Plata, −2 Puntos Verdes", optB: "Energía limpia. −150 Plata, +2 Puntos Verdes" },
      { title: "FAST FASHION DIGITAL", desc: "Una tendencia viral hace explotar la demanda de productos baratos y rápidos de fabricar.", optA: "Producción masiva desechable. +450 Plata, −4 Puntos Verdes", optB: "Producción consciente. −150 Plata, +3 Puntos Verdes" },
      { title: "IMPORTACIÓN MASIVA", desc: "Productos extranjeros baratos llegan en barcos altamente contaminantes.", optA: "Importar barato. +250 Plata, −2 Puntos Verdes", optB: "Producción local. −100 Plata, +2 Puntos Verdes" },
      { title: "DESCARGA AL RÍO", desc: "Tratar aguas residuales es caro y lento.", optA: "Descarga ilegal. Ahorras 300 Plata, −4 Puntos Verdes", optB: "Planta de tratamiento. −250 Plata, +3 Puntos Verdes" },
    ],
  },
  preguntas: {
    label: "Preguntas ?",
    color: "#C87ECF",
    bg: "#FAF0FC",
    border: "#C87ECF",
    icon: "?",
    iconColor: "#8B2BA0",
    cards: [
      { title: "¿Qué práctica ayuda más al planeta: reparar un producto o comprar uno nuevo constantemente?", answer: "Reparar un producto." },
      { title: "¿Qué es una energía renovable?", answer: "Una fuente de energía que no se agota fácilmente y proviene de recursos naturales." },
      { title: "¿Qué color suele representar el reciclaje y la sustentabilidad?", answer: "Verde." },
      { title: "¿Cuál de estos materiales tarda más en degradarse: papel, vidrio o cáscara de fruta?", answer: "Vidrio." },
      { title: "¿Qué busca reducir la economía circular?", answer: "Los residuos y el desperdicio de recursos." },
      { title: "¿Qué acción es más sustentable: reutilizar o botar un producto?", answer: "Reutilizar." },
      { title: "¿Qué empresa tendría menor impacto ambiental: una que recicla o una que reduce sus residuos desde el inicio?", answer: "La que reduce residuos desde el inicio." },
      { title: "¿Qué significa reciclar?", answer: "Transformar residuos en nuevos materiales o productos." },
      { title: "¿Qué transporte genera menos contaminación: bicicleta o automóvil?", answer: "Bicicleta." },
      { title: "¿Qué significa reducir en las \"3R\"?", answer: "Disminuir el consumo y la generación de residuos." },
      { title: "¿Qué se puede hacer con residuos orgánicos para aprovecharlos nuevamente?", answer: "Compostaje." },
      { title: "¿Qué contamina menos: una bolsa reutilizable o bolsas plásticas desechables?", answer: "La bolsa reutilizable." },
      { title: "¿Qué gas contribuye principalmente al calentamiento global?", answer: "Dióxido de carbono (CO₂)." },
      { title: "¿Qué significa reutilizar?", answer: "Volver a usar un producto o material en vez de desecharlo." },
      { title: "¿Cuál es el principal objetivo de una empresa sustentable?", answer: "Generar ganancias reduciendo el impacto ambiental." },
      { title: "¿Qué recurso natural ayuda a producir energía eólica?", answer: "El viento." },
      { title: "¿Qué es el greenwashing?", answer: "Fingir o exagerar que una empresa es ecológica sin realmente serlo." },
      { title: "¿Qué significa obsolescencia programada?", answer: "Diseñar productos para que funcionen durante un tiempo limitado." },
      { title: "¿Qué significa compostar?", answer: "Transformar residuos orgánicos en abono natural." },
      { title: "¿Qué significa la huella de carbono?", answer: "La cantidad de gases contaminantes que genera una persona, empresa o actividad." },
      { title: "¿Qué es la logística inversa?", answer: "Un sistema donde productos o envases regresan a la empresa para reutilizarse o reciclarse." },
      { title: "¿Qué pasa si una empresa contamina demasiado?", answer: "Puede recibir multas o sanciones ambientales." },
      { title: "¿Qué material puede reciclarse muchas veces sin perder calidad?", answer: "El vidrio." },
      { title: "¿Cuál es la diferencia principal entre economía lineal y economía circular?", answer: "La economía lineal produce, usa y desecha; la circular busca reutilizar, reparar y reciclar los recursos." },
    ],
  },
};

function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

export default function App() {
  const [activeDeck, setActiveDeck] = useState(null);
  const [deck, setDeck] = useState([]);
  const [index, setIndex] = useState(0);
  const [flipped, setFlipped] = useState(false);
  const [showAnswer, setShowAnswer] = useState(false);
  const [animating, setAnimating] = useState(false);
  const [cardKey, setCardKey] = useState(0);

  const openDeck = (key) => {
    setActiveDeck(key);
    setDeck(shuffle(DECKS[key].cards));
    setIndex(0);
    setFlipped(false);
    setShowAnswer(false);
    setCardKey(k => k + 1);
  };

  const next = () => {
    if (animating) return;
    setAnimating(true);
    setTimeout(() => {
      setIndex(i => (i + 1) % deck.length);
      setFlipped(false);
      setShowAnswer(false);
      setCardKey(k => k + 1);
      setAnimating(false);
    }, 300);
  };

  const prev = () => {
    if (animating) return;
    setAnimating(true);
    setTimeout(() => {
      setIndex(i => (i - 1 + deck.length) % deck.length);
      setFlipped(false);
      setShowAnswer(false);
      setCardKey(k => k + 1);
      setAnimating(false);
    }, 300);
  };

  const reshuffle = () => {
    setDeck(shuffle(DECKS[activeDeck].cards));
    setIndex(0);
    setFlipped(false);
    setShowAnswer(false);
    setCardKey(k => k + 1);
  };

  const card = deck[index];
  const deckInfo = activeDeck ? DECKS[activeDeck] : null;

  return (
    <div style={{ minHeight: "100vh", background: "#F5F0E8", fontFamily: "'Georgia', serif", display: "flex", flexDirection: "column", alignItems: "center" }}>
      {/* Header */}
      <div style={{ width: "100%", background: "#2D5A27", padding: "20px 0 16px", textAlign: "center", boxShadow: "0 4px 20px rgba(0,0,0,0.2)" }}>
        <div style={{ fontSize: 13, color: "#A8D5A0", letterSpacing: 3, textTransform: "uppercase", marginBottom: 4 }}>Juego de Mesa</div>
        <div style={{ fontSize: 36, fontWeight: "bold", color: "#F5F0E8", letterSpacing: -1 }}>🌿 Circular Corp</div>
        <div style={{ fontSize: 12, color: "#7DB87A", marginTop: 4 }}>Sortea las tarjetas del juego</div>
      </div>

      {!activeDeck ? (
        // Deck selector
        <div style={{ maxWidth: 480, width: "100%", padding: "32px 16px" }}>
          <div style={{ textAlign: "center", marginBottom: 28, color: "#5A4A3A", fontSize: 15 }}>
            Elige un mazo para sortear una carta al azar
          </div>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
            {Object.entries(DECKS).map(([key, d]) => (
              <button
                key={key}
                onClick={() => openDeck(key)}
                style={{
                  background: d.bg,
                  border: `3px solid ${d.border}`,
                  borderRadius: 18,
                  padding: "24px 12px",
                  cursor: "pointer",
                  display: "flex",
                  flexDirection: "column",
                  alignItems: "center",
                  gap: 10,
                  transition: "transform 0.15s, box-shadow 0.15s",
                  boxShadow: "0 4px 12px rgba(0,0,0,0.08)",
                }}
                onMouseEnter={e => { e.currentTarget.style.transform = "translateY(-3px)"; e.currentTarget.style.boxShadow = `0 8px 24px ${d.border}44`; }}
                onMouseLeave={e => { e.currentTarget.style.transform = ""; e.currentTarget.style.boxShadow = "0 4px 12px rgba(0,0,0,0.08)"; }}
              >
                <div style={{
                  width: 56, height: 72, background: d.color, borderRadius: 10,
                  display: "flex", alignItems: "center", justifyContent: "center",
                  fontSize: 32, color: "white", fontWeight: "bold", boxShadow: `0 4px 10px ${d.color}88`
                }}>
                  {d.icon === "＋" ? <span style={{ color: "#fff", fontSize: 28 }}>✦</span> : d.icon === "−" ? <span style={{ color: "#fff", fontSize: 28 }}>⚡</span> : key === "decisiones" ? <span style={{ fontSize: 26 }}>🌿</span> : <span style={{ fontSize: 24 }}>❓</span>}
                </div>
                <div style={{ fontSize: 13, fontWeight: "bold", color: d.color, textAlign: "center", lineHeight: 1.3 }}>{d.label}</div>
                <div style={{ fontSize: 11, color: "#888", background: "#fff8", borderRadius: 20, padding: "2px 10px" }}>{d.cards.length} cartas</div>
              </button>
            ))}
          </div>
          <div style={{ textAlign: "center", marginTop: 28, padding: "16px", background: "#fff", borderRadius: 14, border: "2px dashed #C8B88A", color: "#8A7A6A", fontSize: 12, lineHeight: 1.6 }}>
            🏆 Gana quien acumule más <strong>Puntos Verdes</strong> al completar 2 vueltas al tablero manteniendo saldo positivo.
          </div>
        </div>
      ) : (
        // Card viewer
        <div style={{ maxWidth: 420, width: "100%", padding: "20px 16px 32px" }}>
          {/* Back button + deck info */}
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 16 }}>
            <button onClick={() => setActiveDeck(null)} style={{ background: "none", border: "none", cursor: "pointer", color: "#2D5A27", fontSize: 14, fontWeight: "bold", padding: "6px 12px", borderRadius: 8, background: "#D4EAD0" }}>
              ← Mazos
            </button>
            <span style={{ fontSize: 13, color: deckInfo.color, fontWeight: "bold" }}>{deckInfo.label}</span>
            <button onClick={reshuffle} style={{ background: "none", border: "none", cursor: "pointer", color: "#888", fontSize: 13, padding: "6px 10px", borderRadius: 8, background: "#F0EAE0" }}>
              🔀 Mezclar
            </button>
          </div>

          {/* Progress */}
          <div style={{ textAlign: "center", marginBottom: 12, fontSize: 12, color: "#888" }}>
            Carta {index + 1} de {deck.length}
          </div>
          <div style={{ height: 4, background: "#E0D8CC", borderRadius: 2, marginBottom: 20, overflow: "hidden" }}>
            <div style={{ height: "100%", background: deckInfo.color, width: `${((index + 1) / deck.length) * 100}%`, borderRadius: 2, transition: "width 0.3s" }} />
          </div>

          {/* Card */}
          <div
            key={cardKey}
            onClick={() => activeDeck === "preguntas" && setShowAnswer(s => !s)}
            style={{
              background: deckInfo.bg,
              border: `3px solid ${deckInfo.border}`,
              borderRadius: 20,
              minHeight: 300,
              padding: 24,
              boxShadow: `0 8px 32px ${deckInfo.color}33`,
              cursor: activeDeck === "preguntas" ? "pointer" : "default",
              animation: "fadeIn 0.3s ease",
              position: "relative",
              overflow: "hidden",
            }}
          >
            {/* Decorative corner icons */}
            <div style={{ position: "absolute", top: 14, left: 14, fontSize: 22, opacity: 0.4, color: deckInfo.color }}>
              {activeDeck === "estrategias" ? "＋" : activeDeck === "situaciones" ? "−" : "?"}
            </div>
            <div style={{ position: "absolute", bottom: 14, right: 14, fontSize: 22, opacity: 0.4, color: deckInfo.color, transform: "rotate(180deg)" }}>
              {activeDeck === "estrategias" ? "＋" : activeDeck === "situaciones" ? "−" : "?"}
            </div>

            {/* Card content */}
            <div style={{ textAlign: "center", paddingTop: 10 }}>
              <div style={{ fontWeight: "bold", fontSize: 16, color: deckInfo.color, marginBottom: 14, letterSpacing: 0.5, textTransform: "uppercase", lineHeight: 1.3 }}>
                {card.title}
              </div>

              {activeDeck === "estrategias" && (
                <>
                  <div style={{ fontSize: 13, color: "#5A4A3A", lineHeight: 1.6, marginBottom: 20 }}>{card.desc}</div>
                  <div style={{ display: "flex", justifyContent: "center", gap: 16 }}>
                    <div style={{ background: "#FFF3CD", border: "2px solid #E8A020", borderRadius: 12, padding: "8px 18px", fontSize: 14, fontWeight: "bold", color: "#8A6010" }}>
                      💰 ${card.price} Plata
                    </div>
                    <div style={{ background: "#D4EAD0", border: "2px solid #5CB85C", borderRadius: 12, padding: "8px 18px", fontSize: 14, fontWeight: "bold", color: "#2D5A27" }}>
                      🌱 {card.pts} PV
                    </div>
                  </div>
                </>
              )}

              {activeDeck === "situaciones" && (
                <>
                  <div style={{ fontSize: 13, color: "#5A4A3A", lineHeight: 1.6, marginBottom: 20 }}>{card.desc}</div>
                  <div style={{ background: "#E8F7FC", border: "2px solid #2BA8C8", borderRadius: 12, padding: "10px 16px", fontSize: 13, color: "#1A6A7A", fontWeight: "bold", textAlign: "center" }}>
                    ⚡ {card.effect}
                  </div>
                </>
              )}

              {activeDeck === "decisiones" && (
                <>
                  <div style={{ fontSize: 13, color: "#5A4A3A", lineHeight: 1.6, marginBottom: 16, fontStyle: "italic" }}>{card.desc}</div>
                  <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
                    <div style={{ background: "#FFF0F0", border: "2px solid #E8A0A0", borderRadius: 12, padding: "10px 14px", fontSize: 12, color: "#8A3030", textAlign: "left" }}>
                      <strong>Opción A:</strong> {card.optA}
                    </div>
                    <div style={{ background: "#F0FAF0", border: "2px solid #5CB85C", borderRadius: 12, padding: "10px 14px", fontSize: 12, color: "#2D5A27", textAlign: "left" }}>
                      <strong>Opción B:</strong> {card.optB}
                    </div>
                  </div>
                </>
              )}

              {activeDeck === "preguntas" && (
                <>
                  <div style={{ fontSize: 14, color: "#5A4A3A", lineHeight: 1.7, marginBottom: 20 }}>{card.title}</div>
                  {!showAnswer ? (
                    <div style={{ background: "#F0EAE0", border: "2px dashed #C87ECF", borderRadius: 12, padding: "12px", fontSize: 13, color: "#8A6A8A", cursor: "pointer" }}>
                      Toca para revelar la respuesta 👆
                    </div>
                  ) : (
                    <div style={{ background: "#FAF0FC", border: "2px solid #C87ECF", borderRadius: 12, padding: "12px 16px", fontSize: 14, color: "#5A2A6A", fontWeight: "bold", animation: "fadeIn 0.3s ease" }}>
                      ✅ {card.answer}
                    </div>
                  )}
                </>
              )}
            </div>
          </div>

          {/* Navigation */}
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: 24, gap: 12 }}>
            <button onClick={prev} style={{
              flex: 1, padding: "14px", borderRadius: 14, border: `2px solid ${deckInfo.border}`,
              background: "white", color: deckInfo.color, fontWeight: "bold", fontSize: 15,
              cursor: "pointer", transition: "all 0.15s"
            }}
              onMouseEnter={e => e.currentTarget.style.background = deckInfo.bg}
              onMouseLeave={e => e.currentTarget.style.background = "white"}
            >
              ← Anterior
            </button>
            <button onClick={next} style={{
              flex: 1, padding: "14px", borderRadius: 14, border: "none",
              background: deckInfo.color, color: "white", fontWeight: "bold", fontSize: 15,
              cursor: "pointer", boxShadow: `0 4px 16px ${deckInfo.color}66`, transition: "all 0.15s"
            }}
              onMouseEnter={e => e.currentTarget.style.opacity = "0.9"}
              onMouseLeave={e => e.currentTarget.style.opacity = "1"}
            >
              Siguiente →
            </button>
          </div>
        </div>
      )}

      <style>{`
        @keyframes fadeIn {
          from { opacity: 0; transform: translateY(8px); }
          to { opacity: 1; transform: translateY(0); }
        }
      `}</style>
    </div>
  );
}

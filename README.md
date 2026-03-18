import React, { useState, useEffect } from 'react';
import { 
  Rocket, 
  Users, 
  Target, 
  TrendingUp, 
  Zap, 
  Globe, 
  Award, 
  CheckCircle, 
  ArrowRight,
  MessageCircle,
  Cpu,
  Database,
  Search,
  PenTool,
  Heart,
  Lightbulb,
  Smartphone
} from 'lucide-react';

const App = () => {
  const [activeEra, setActiveEra] = useState(0);
  const [simulationStep, setSimulationStep] = useState(0);
  const [userChallenge, setUserChallenge] = useState({ client: '', problem: '', channel: '' });
  const [surveyAnswered, setSurveyAnswered] = useState(false);

  const eras = [
    { title: "1ra Era: Producto", focus: "Producción en masa", description: "El centro es el producto. Se busca calidad y eficiencia.", example: "Un emprendimiento de jabones que solo comunica sus ingredientes básicos." },
    { title: "2da Era: Cliente", focus: "Satisfacción y Retención", description: "Se entiende que el cliente tiene opciones. Hay que segmentar.", example: "Ofrecer jabones específicos para piel seca o grasa." },
    { title: "3ra Era: Persona", focus: "Valores y Propósito", description: "El cliente busca marcas con valores que resuenen con su ser.", example: "Jabones artesanales con empaque biodegradable y apoyo a comunidades locales." },
    { title: "4ta Era: Comunidad", focus: "Conectividad Social", description: "Marketing de recomendación y redes sociales.", example: "Crear un grupo de Facebook de 'Vivir Natural' donde se comparten tips de uso." },
    { title: "5ta Era: Datos", focus: "Personalización", description: "Usar información para hablarle al cliente de forma única.", example: "Enviar un recordatorio cuando el jabón del cliente esté por terminarse basándose en su compra anterior." },
    { title: "6ta Era: IA", focus: "Inteligencia Predictiva", description: "Algoritmos que anticipan necesidades y crean contenido dinámico.", example: "Un chatbot que recomienda la rutina de skin-care ideal mediante el análisis de una foto." }
  ];

  const tips = [
    { icon: <MessageCircle />, title: "Escucha Activa", text: "Lee comentarios y encuestas.", example: "Si tus clientes dicen que el envío es lento, crea un 'Pick-up point'." },
    { icon: <Award />, title: "Marca Auténtica", text: "No copies, sé tú.", example: "Muestra el detrás de cámaras de tu taller." },
    { icon: <Globe />, title: "Crea Comunidad", text: "Usa redes para unir personas.", example: "Haz sesiones en vivo respondiendo dudas." },
    { icon: <Heart />, title: "Experiencias +", text: "Sorprende en cada contacto.", example: "Agrega una nota escrita a mano en cada pedido." },
    { icon: <Zap />, title: "Constancia", text: "Mantén un ritmo de comunicación.", example: "Publica contenido de valor 3 veces por semana." },
    { icon: <Lightbulb />, title: "Diferénciate", text: "Encuentra tu ventaja única.", example: "Ofrece la garantía más larga del mercado." },
    { icon: <Cpu />, title: "Usa IA", text: "Optimiza tu tiempo.", example: "Usa ChatGPT para lluvia de ideas de contenido." }
  ];

  return (
    <div className="min-h-screen bg-slate-900 text-white font-sans selection:bg-purple-500">
      {/* 1. HERO SECTION */}
      <section className="relative overflow-hidden pt-20 pb-32 px-6">
        <div className="absolute top-0 left-1/2 -translate-x-1/2 w-[800px] h-[600px] bg-purple-600/20 blur-[120px] rounded-full -z-10"></div>
        <div className="max-w-6xl mx-auto text-center">
          <div className="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/5 border border-white/10 mb-8 animate-bounce">
            <Rocket className="w-4 h-4 text-purple-400" />
            <span className="text-sm font-medium tracking-wide uppercase">Potencia tu emprendimiento</span>
          </div>
          <h1 className="text-5xl md:text-7xl font-extrabold mb-6 leading-tight bg-gradient-to-r from-white via-purple-200 to-purple-400 bg-clip-text text-transparent">
            Conecta con tus clientes: <br /> Comunicación de Mercados
          </h1>
          <p className="text-xl md:text-2xl text-slate-400 max-w-3xl mx-auto leading-relaxed">
            La comunicación estratégica no es solo hablar; es el puente que transforma un producto en una marca inolvidable que crece contigo.
          </p>
          <div className="mt-10 flex justify-center gap-4">
            <button className="px-8 py-4 bg-purple-600 hover:bg-purple-500 rounded-xl font-bold transition-all transform hover:scale-105 shadow-lg shadow-purple-600/30">
              Comenzar a aprender
            </button>
          </div>
        </div>
      </section>

      {/* 2. INTRODUCCIÓN INTERACTIVA */}
      <section className="py-24 px-6 bg-slate-800/50">
        <div className="max-w-4xl mx-auto">
          <div className="grid md:grid-cols-2 gap-12 items-center">
            <div>
              <h2 className="text-3xl font-bold mb-6">¿Qué es la CIM?</h2>
              <p className="text-slate-300 mb-6 text-lg">
                La <strong>Comunicación Integrada de Mercados (CIM)</strong> es el proceso de coordinar todos tus mensajes (redes sociales, publicidad, empaque, atención al cliente) para que digan lo mismo de forma coherente.
              </p>
              <p className="text-slate-400">
                Para un emprendedor, esto significa que no importa dónde te encuentren, tu marca siempre se sentirá profesional y confiable.
              </p>
            </div>
            <div className="bg-white/5 p-8 rounded-3xl border border-white/10 backdrop-blur-sm">
              {!surveyAnswered ? (
                <>
                  <h3 className="text-xl font-bold mb-4 flex items-center gap-2">
                    <Users className="text-purple-400" /> Mini Encuesta
                  </h3>
                  <p className="text-sm text-slate-400 mb-6">¿Cómo te comunicas hoy con tus clientes?</p>
                  <div className="space-y-3">
                    {["Por instinto, cuando tengo tiempo", "Solo publico en Instagram", "Tengo un plan organizado", "Casi no me comunico"].map((opt, i) => (
                      <button 
                        key={i} 
                        onClick={() => setSurveyAnswered(true)}
                        className="w-full text-left p-4 rounded-xl bg-white/5 hover:bg-white/10 border border-white/5 transition-colors text-sm"
                      >
                        {opt}
                      </button>
                    ))}
                  </div>
                </>
              ) : (
                <div className="text-center py-8">
                  <CheckCircle className="w-16 h-16 text-green-400 mx-auto mb-4 animate-pulse" />
                  <h3 className="text-xl font-bold">¡Excelente primer paso!</h3>
                  <p className="text-slate-400 mt-2">Reconocer dónde estamos es clave para evolucionar. Sigue bajando para ver cómo el marketing ha cambiado.</p>
                </div>
              )}
            </div>
          </div>
        </div>
      </section>

      {/* 3. LAS ERAS DEL MARKETING */}
      <section className="py-24 px-6 overflow-hidden">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl font-bold mb-4">Las 6 Eras del Marketing</h2>
            <p className="text-slate-400">Haz clic en cada era para ver cómo aplicarla hoy mismo.</p>
          </div>
          
          <div className="relative">
            {/* Línea decorativa */}
            <div className="hidden md:block absolute top-12 left-0 w-full h-1 bg-gradient-to-r from-purple-900 via-purple-500 to-purple-900 rounded-full"></div>
            
            <div className="grid grid-cols-2 md:grid-cols-6 gap-4 relative z-10">
              {eras.map((era, index) => (
                <button
                  key={index}
                  onClick={() => setActiveEra(index)}
                  className={`flex flex-col items-center p-4 rounded-2xl transition-all duration-300 ${activeEra === index ? 'bg-purple-600 scale-110' : 'bg-white/5 hover:bg-white/10'}`}
                >
                  <div className={`w-12 h-12 rounded-full flex items-center justify-center mb-4 ${activeEra === index ? 'bg-white text-purple-600' : 'bg-purple-500/20 text-purple-400'}`}>
                    {index + 1}
                  </div>
                  <span className="text-xs font-bold text-center leading-tight">{era.title.split(': ')[0]}</span>
                </button>
              ))}
            </div>

            <div className="mt-12 bg-white/5 border border-white/10 p-8 rounded-3xl min-h-[250px] flex flex-col justify-center animate-in fade-in zoom-in duration-500">
              <div className="flex flex-col md:flex-row gap-8 items-center">
                <div className="md:w-1/3 text-center md:text-left">
                  <h3 className="text-2xl font-bold text-purple-400 mb-2">{eras[activeEra].title}</h3>
                  <p className="text-sm font-semibold uppercase tracking-widest text-slate-500">{eras[activeEra].focus}</p>
                </div>
                <div className="md:w-2/3 border-l border-white/10 md:pl-8">
                  <p className="text-lg mb-4 text-slate-200">{eras[activeEra].description}</p>
                  <div className="bg-purple-900/30 p-4 rounded-xl border border-purple-500/20 italic text-slate-300">
                    <span className="font-bold text-purple-400">Ejemplo práctico:</span> {eras[activeEra].example}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* 4. PLAN DE COMUNICACIÓN - MÉTODO CIENTÍFICO */}
      <section className="py-24 px-6 bg-slate-900 relative">
        <div className="max-w-6xl mx-auto">
          <div className="flex flex-col md:flex-row gap-16 items-center">
            <div className="md:w-1/2">
              <h2 className="text-4xl font-bold mb-8">Estrategia con Rigor Científico</h2>
              <p className="text-slate-400 mb-8 text-lg">
                No lances flechas al aire. La comunicación efectiva se basa en un proceso lógico que reduce el riesgo de pérdida de dinero y tiempo.
              </p>
              
              <div className="space-y-6">
                {[
                  { t: "1. Diagnóstico", d: "Conoce el problema o necesidad real del cliente." },
                  { t: "2. Hipótesis", d: "Crea metas y objetivos (Si hago X, lograré Y)." },
                  { t: "3. Acción", d: "Ejecuta la estrategia en los canales elegidos." },
                  { t: "4. Evaluación", d: "Mide resultados y ajusta para mejorar." }
                ].map((step, i) => (
                  <div key={i} className="flex gap-4 items-start">
                    <div className="w-8 h-8 rounded-lg bg-purple-500 flex-shrink-0 flex items-center justify-center font-bold">{i+1}</div>
                    <div>
                      <h4 className="font-bold">{step.t}</h4>
                      <p className="text-slate-400 text-sm">{step.d}</p>
                    </div>
                  </div>
                ))}
              </div>
            </div>

            <div className="md:w-1/2 w-full">
              <div className="bg-gradient-to-br from-indigo-900 to-slate-800 p-8 rounded-[40px] border border-white/10 shadow-2xl">
                <h3 className="text-xl font-bold mb-6 flex items-center gap-2">
                  <TrendingUp className="text-cyan-400" /> Simulador de Plan
                </h3>
                
                <div className="space-y-6">
                  {simulationStep === 0 && (
                    <div className="animate-in slide-in-from-right duration-300">
                      <p className="mb-4 font-medium italic text-cyan-300">"Siento que nadie conoce mi tienda de accesorios ecológicos..."</p>
                      <button onClick={() => setSimulationStep(1)} className="w-full p-4 bg-white/10 rounded-xl hover:bg-white/20 transition-all text-sm font-bold flex justify-between items-center">
                        Crear Hipótesis <ArrowRight className="w-4 h-4" />
                      </button>
                    </div>
                  )}
                  {simulationStep === 1 && (
                    <div className="animate-in slide-in-from-right duration-300">
                      <p className="mb-4 text-sm text-slate-300"><strong>Hipótesis:</strong> "Si hago videos de los beneficios del bambú, atraeré a 50 clientes nuevos."</p>
                      <button onClick={() => setSimulationStep(2)} className="w-full p-4 bg-white/10 rounded-xl hover:bg-white/20 transition-all text-sm font-bold flex justify-between items-center">
                        Ejecutar Acción <ArrowRight className="w-4 h-4" />
                      </button>
                    </div>
                  )}
                  {simulationStep === 2 && (
                    <div className="animate-in slide-in-from-right duration-300">
                      <p className="mb-4 text-sm text-slate-300"><strong>Acción:</strong> Campaña en TikTok con retos de sostenibilidad.</p>
                      <button onClick={() => setSimulationStep(3)} className="w-full p-4 bg-white/10 rounded-xl hover:bg-white/20 transition-all text-sm font-bold flex justify-between items-center">
                        Ver Resultados <ArrowRight className="w-4 h-4" />
                      </button>
                    </div>
                  )}
                  {simulationStep === 3 && (
                    <div className="animate-in slide-in-from-right duration-300 text-center py-4">
                      <div className="inline-block bg-green-500/20 text-green-400 px-4 py-2 rounded-lg font-bold mb-4">
                        ¡Métrica superada! +65 clientes.
                      </div>
                      <p className="text-sm text-slate-400">Aprendizaje: El video corto funciona mejor para este nicho.</p>
                      <button onClick={() => setSimulationStep(0)} className="mt-6 text-xs underline text-slate-500">Reiniciar ejemplo</button>
                    </div>
                  )}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* 5. OBJETIVOS: PRODUCCIÓN VS IMPACTO */}
      <section className="py-24 px-6 bg-white/5">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl font-bold mb-4">No mezcles tus Objetivos</h2>
            <p className="text-slate-400">Para avanzar, debes distinguir entre lo que haces y lo que logras.</p>
          </div>

          <div className="grid md:grid-cols-2 gap-8">
            <div className="group p-1 bg-gradient-to-b from-purple-500/20 to-transparent rounded-3xl">
              <div className="bg-slate-900 p-10 rounded-[calc(1.5rem-1px)] h-full">
                <div className="w-14 h-14 bg-purple-500/10 text-purple-400 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                  <PenTool className="w-8 h-8" />
                </div>
                <h3 className="text-2xl font-bold mb-4">Objetivos de Producción</h3>
                <p className="text-slate-400 mb-6">Se refieren a los <strong>entregables técnicos</strong>. Es lo que tu equipo o tú tienen que fabricar.</p>
                <ul className="space-y-3 text-sm">
                  <li className="flex gap-2 items-center text-slate-300 bg-white/5 p-3 rounded-lg border border-white/5">
                    <CheckCircle className="w-4 h-4 text-purple-500" /> "Diseñar 12 posts para el mes"
                  </li>
                  <li className="flex gap-2 items-center text-slate-300 bg-white/5 p-3 rounded-lg border border-white/5">
                    <CheckCircle className="w-4 h-4 text-purple-500" /> "Grabar 3 tutoriales de uso"
                  </li>
                </ul>
              </div>
            </div>

            <div className="group p-1 bg-gradient-to-b from-cyan-500/20 to-transparent rounded-3xl">
              <div className="bg-slate-900 p-10 rounded-[calc(1.5rem-1px)] h-full">
                <div className="w-14 h-14 bg-cyan-500/10 text-cyan-400 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                  <Target className="w-8 h-8" />
                </div>
                <h3 className="text-2xl font-bold mb-4">Objetivos de Impacto</h3>
                <p className="text-slate-400 mb-6">Se refieren al <strong>cambio de conducta</strong> en el consumidor. Lo que realmente mueve el negocio.</p>
                <ul className="space-y-3 text-sm">
                  <li className="flex gap-2 items-center text-slate-300 bg-white/5 p-3 rounded-lg border border-white/5">
                    <CheckCircle className="w-4 h-4 text-cyan-500" /> "Aumentar recordación de marca un 20%"
                  </li>
                  <li className="flex gap-2 items-center text-slate-300 bg-white/5 p-3 rounded-lg border border-white/5">
                    <CheckCircle className="w-4 h-4 text-cyan-500" /> "Fidelizar al 15% de clientes actuales"
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* 6. CONECTIVIDAD, EXPERIENCIA, SOCIAL */}
      <section className="py-24 px-6 relative overflow-hidden">
        <div className="max-w-6xl mx-auto">
          <div className="flex flex-col md:flex-row gap-12 items-center">
            <div className="md:w-1/2">
               <h2 className="text-4xl font-bold mb-6">La Triada Ganadora</h2>
               <div className="space-y-8">
                  <div className="flex gap-6">
                    <div className="p-4 bg-blue-500/20 rounded-2xl h-fit text-blue-400"><Smartphone /></div>
                    <div>
                      <h4 className="text-xl font-bold">Conectividad</h4>
                      <p className="text-slate-400 mt-2">No es solo tener internet, es estar presente en los dispositivos del cliente en el momento justo.</p>
                    </div>
                  </div>
                  <div className="flex gap-6">
                    <div className="p-4 bg-orange-500/20 rounded-2xl h-fit text-orange-400"><TrendingUp /></div>
                    <div>
                      <h4 className="text-xl font-bold">Experiencia</h4>
                      <p className="text-slate-400 mt-2">¿Cómo se siente navegar tu web o abrir tu paquete? La experiencia debe ser fluida y memorable.</p>
                    </div>
                  </div>
                  <div className="flex gap-6">
                    <div className="p-4 bg-pink-500/20 rounded-2xl h-fit text-pink-400"><Users /></div>
                    <div>
                      <h4 className="text-xl font-bold">Social</h4>
                      <p className="text-slate-400 mt-2">Los clientes ya no solo compran, comentan y comparten. Tu marca debe fomentar la comunidad.</p>
                    </div>
                  </div>
               </div>
            </div>
            <div className="md:w-1/2">
              {/* Diagrama Visual */}
              <div className="relative w-80 h-80 mx-auto">
                <div className="absolute top-0 left-1/2 -translate-x-1/2 w-48 h-48 bg-blue-500/20 rounded-full flex items-center justify-center border border-blue-500/30 animate-pulse">Conectividad</div>
                <div className="absolute bottom-0 left-0 w-48 h-48 bg-orange-500/20 rounded-full flex items-center justify-center border border-orange-500/30 animate-pulse" style={{animationDelay: '1s'}}>Experiencia</div>
                <div className="absolute bottom-0 right-0 w-48 h-48 bg-pink-500/20 rounded-full flex items-center justify-center border border-pink-500/30 animate-pulse" style={{animationDelay: '2s'}}>Social</div>
                <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-20 h-20 bg-white rounded-full flex items-center justify-center text-slate-900 font-bold shadow-2xl z-20">ÉXITO</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* 7. BRANDING PARA EMPRENDEDORES */}
      <section className="py-24 px-6 bg-slate-900">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-16">
            <h2 className="text-4xl font-bold mb-4">Branding: El Alma de tu Negocio</h2>
            <p className="text-slate-400">Es la promesa de valor que el cliente percibe en cada contacto.</p>
          </div>
          
          <div className="grid md:grid-cols-3 gap-6">
            <div className="bg-white/5 p-8 rounded-3xl border border-white/10 hover:border-purple-500 transition-colors">
              <h3 className="text-xl font-bold mb-4 text-purple-400">Identidad de Marca</h3>
              <p className="text-sm text-slate-300 leading-relaxed">Son los elementos que tú controlas: logo, colores, tipografía y tu "voz" (cómo hablas).</p>
              <div className="mt-6 pt-6 border-t border-white/10 italic text-xs text-slate-500">
                Ejemplo: Coca-Cola es roja y habla de felicidad.
              </div>
            </div>
            <div className="bg-white/5 p-8 rounded-3xl border border-white/10 hover:border-cyan-500 transition-colors">
              <h3 className="text-xl font-bold mb-4 text-cyan-400">Imagen de Marca</h3>
              <p className="text-sm text-slate-300 leading-relaxed">Es la percepción del cliente. Tú no la controlas directamente, pero la influyes con tus acciones.</p>
              <div className="mt-6 pt-6 border-t border-white/10 italic text-xs text-slate-500">
                Ejemplo: Apple es percibida como innovación y estatus.
              </div>
            </div>
            <div className="bg-white/5 p-8 rounded-3xl border border-white/10 hover:border-pink-500 transition-colors">
              <h3 className="text-xl font-bold mb-4 text-pink-400">Coherencia</h3>
              <p className="text-sm text-slate-300 leading-relaxed">La clave de un gran emprendimiento es que lo que eres (identidad) coincida con lo que dicen de ti (imagen).</p>
              <div className="mt-6 pt-6 border-t border-white/10 italic text-xs text-slate-500">
                Ejemplo: Si dices ser ecológico, no uses bolsas de plástico.
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* 8. TIPS INTERACTIVOS */}
      <section className="py-24 px-6 overflow-hidden">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-bold mb-12 text-center italic">Tips de Oro para el Camino</h2>
          <div className="flex flex-wrap justify-center gap-6">
            {tips.map((tip, i) => (
              <div key={i} className="w-full md:w-[350px] group perspective">
                <div className="relative transition-all duration-500 preserve-3d group-hover:my-rotate-y-180">
                  {/* Front Side */}
                  <div className="bg-white/5 p-8 rounded-3xl border border-white/10 backface-hidden shadow-xl flex flex-col items-center text-center">
                    <div className="w-16 h-16 bg-gradient-to-br from-purple-500 to-indigo-600 rounded-2xl flex items-center justify-center mb-6 text-white shadow-lg">
                      {tip.icon}
                    </div>
                    <h4 className="text-xl font-bold mb-2">{tip.title}</h4>
                    <p className="text-slate-400 text-sm">{tip.text}</p>
                    <div className="mt-6 text-xs text-purple-400 font-bold tracking-widest uppercase">Pasa el mouse para ver el ejemplo</div>
                  </div>
                  {/* Back Side */}
                  <div className="absolute inset-0 bg-purple-600 p-8 rounded-3xl backface-hidden my-rotate-y-180 flex flex-col items-center justify-center text-center shadow-2xl">
                    <h4 className="text-xl font-bold mb-4 text-white">Aplicación Real</h4>
                    <p className="text-purple-100 text-sm italic">"{tip.example}"</p>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* 9. MINI RETO INTERACTIVO */}
      <section className="py-24 px-6 bg-indigo-600 rounded-[60px] mx-4 my-12 shadow-2xl">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-4xl font-bold mb-8">¡Es tu turno, Emprendedor!</h2>
          <p className="text-indigo-100 mb-12 text-lg">Define las bases de tu comunicación en 3 simples campos.</p>
          
          <div className="bg-white p-8 md:p-12 rounded-[40px] text-slate-900 shadow-2xl">
            <div className="grid md:grid-cols-1 gap-8 text-left">
              <div className="space-y-6">
                <div>
                  <label className="block text-sm font-bold text-slate-500 uppercase mb-2">1. ¿Quién es tu cliente ideal?</label>
                  <input 
                    type="text" 
                    placeholder="Ej: Mamás jóvenes preocupadas por la salud..." 
                    className="w-full p-4 rounded-xl bg-slate-100 border-none focus:ring-2 focus:ring-purple-500 outline-none transition-all"
                    onChange={(e) => setUserChallenge({...userChallenge, client: e.target.value})}
                  />
                </div>
                <div>
                  <label className="block text-sm font-bold text-slate-500 uppercase mb-2">2. ¿Qué problema les solucionas?</label>
                  <input 
                    type="text" 
                    placeholder="Ej: Snacks saludables que a los niños les gusten..." 
                    className="w-full p-4 rounded-xl bg-slate-100 border-none focus:ring-2 focus:ring-purple-500 outline-none transition-all"
                    onChange={(e) => setUserChallenge({...userChallenge, problem: e.target.value})}
                  />
                </div>
                <div>
                  <label className="block text-sm font-bold text-slate-500 uppercase mb-2">3. ¿Cómo te comunicarás con ellos hoy?</label>
                  <select 
                    className="w-full p-4 rounded-xl bg-slate-100 border-none focus:ring-2 focus:ring-purple-500 outline-none transition-all appearance-none"
                    onChange={(e) => setUserChallenge({...userChallenge, channel: e.target.value})}
                  >
                    <option value="">Selecciona un canal principal</option>
                    <option>Instagram (Visual y Estilo de vida)</option>
                    <option>WhatsApp (Directo y Personalizado)</option>
                    <option>TikTok (Educativo y Dinámico)</option>
                    <option>Newsletter (Profundo y Exclusivo)</option>
                  </select>
                </div>
              </div>

              {userChallenge.client && userChallenge.problem && userChallenge.channel && (
                <div className="mt-8 p-8 bg-purple-50 rounded-2xl border-2 border-dashed border-purple-200 animate-in fade-in zoom-in">
                  <h4 className="font-bold text-purple-600 mb-4 flex items-center gap-2 italic">
                    <CheckCircle className="w-5 h-5" /> Tu Estrategia BrandPulse:
                  </h4>
                  <p className="text-slate-700 leading-relaxed">
                    Vas a ayudar a <strong>{userChallenge.client}</strong> solucionando el problema de <strong>{userChallenge.problem}</strong>. 
                    Para conectar, usarás <strong>{userChallenge.channel}</strong> como tu canal principal de confianza. 
                    ¡Ahora sé constante y mide tus resultados!
                  </p>
                </div>
              )}
            </div>
          </div>
        </div>
      </section>

      {/* 10. CONCLUSIÓN INSPIRADORA */}
      <footer className="py-24 px-6 border-t border-white/5">
        <div className="max-w-4xl mx-auto text-center">
          <div className="w-20 h-20 bg-gradient-to-br from-white to-slate-400 rounded-3xl mx-auto mb-8 flex items-center justify-center rotate-12 shadow-2xl">
            <Zap className="w-10 h-10 text-slate-900" />
          </div>
          <h2 className="text-4xl font-bold mb-6">Tu comunicación es tu crecimiento</h2>
          <p className="text-slate-400 text-lg mb-12">
            Una buena comunicación de mercados no es un gasto, es una inversión. 
            Te ayuda a <strong>vender más</strong>, crea <strong>relaciones duraderas</strong>, 
            fortalece tu <strong>marca</strong> y atrae <strong>oportunidades</strong> que hoy ni siquiera imaginas.
          </p>
          <div className="flex justify-center gap-8 text-slate-500 font-bold uppercase tracking-widest text-xs">
            <span>© 2024 BrandPulse Academy</span>
            <span>Diseño x Marketing Estratégico</span>
          </div>
        </div>
      </footer>

      {/* Custom Styles for rotation and perspective */}
      <style>{`
        .perspective { perspective: 1000px; }
        .preserve-3d { transform-style: preserve-3d; }
        .backface-hidden { backface-visibility: hidden; }
        .my-rotate-y-180 { transform: rotateY(180deg); }
      `}</style>
    </div>
  );
};

export default App;# Mercadeo

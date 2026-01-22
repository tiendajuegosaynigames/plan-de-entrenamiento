import React, { useState, useEffect } from 'react';
import { Calendar, CheckCircle2, Circle, Clock, ChevronRight, ChevronLeft, Info, Dumbbell, Trophy, TrendingUp, Heart, Play } from 'lucide-react';

const TRAINING_DATA = {
  mesocycles: [
    { id: 1, name: "Adaptación Anatómica", weeks: [1, 2, 3, 4], color: "#10b981", description: "Preparación de tejidos y articulaciones" },
    { id: 2, name: "Fuerza Básica", weeks: [5, 6, 7, 8], color: "#3b82f6", description: "Construcción de base de fuerza" },
    { id: 3, name: "Fuerza-Potencia", weeks: [9, 10, 11, 12], color: "#8b5cf6", description: "Conversión de fuerza en potencia" },
    { id: 4, name: "Mantenimiento", weeks: [13, 14, 15, 16], color: "#f59e0b", description: "Mantener adaptaciones y prevenir lesiones" },
    { id: 5, name: "Potencia Específica", weeks: [17, 18, 19, 20], color: "#ef4444", description: "Máxima transferencia al rendimiento" },
    { id: 6, name: "Tapering y Pico", weeks: [21, 22, 23, 24], color: "#ec4899", description: "Reducir fatiga y optimizar rendimiento" }
  ]
};

// Base template for weekly exercises
const createWeekTemplate = (weekNum, mesocycle) => {
  // Determine intensity and volume based on mesocycle
  const progressions = {
    1: { // Adaptación Anatómica (weeks 1-4)
      squatSets: 3, squatReps: 12, squatWeight: "ligero-moderado",
      rdlSets: 3, rdlReps: 12,
      plankTime: weekNum <= 2 ? "30s" : "40s",
      copenhagenTime: "15-20s"
    },
    2: { // Fuerza Básica (weeks 5-8)
      squatSets: 4, squatReps: 10, squatWeight: "moderado (70%)",
      rdlSets: 4, rdlReps: 8,
      plankTime: "45s",
      copenhagenTime: "20-25s"
    },
    3: { // Fuerza-Potencia (weeks 9-12)
      squatSets: weekNum <= 10 ? 4 : 5, squatReps: weekNum <= 10 ? 8 : 5, squatWeight: "pesado (75-85%)",
      rdlSets: 4, rdlReps: weekNum <= 10 ? 8 : 5,
      plankTime: "45s",
      copenhagenTime: "25-30s"
    },
    4: { // Mantenimiento (weeks 13-16)
      squatSets: 3, squatReps: 6, squatWeight: "moderado-pesado (75-80%)",
      rdlSets: 3, rdlReps: 6,
      plankTime: "40s",
      copenhagenTime: "30s"
    },
    5: { // Potencia Específica (weeks 17-20)
      squatSets: 5, squatReps: 5, squatWeight: "pesado explosivo (80-85%)",
      rdlSets: 4, rdlReps: 5,
      plankTime: "45s",
      copenhagenTime: "30s"
    },
    6: { // Tapering (weeks 21-24)
      squatSets: weekNum <= 22 ? 3 : 2, squatReps: 3, squatWeight: "pesado (85-90%)",
      rdlSets: weekNum <= 22 ? 3 : 2, rdlReps: 3,
      plankTime: "30s",
      copenhagenTime: "20s"
    }
  };

  const prog = progressions[mesocycle];

  return {
    mesocycle: mesocycle,
    days: {
      monday: {
        name: mesocycle <= 2 ? "Fuerza General" : mesocycle <= 4 ? "Fuerza Máxima" : "Fuerza Explosiva",
        type: "gym",
        exercises: [
          { name: "Calentamiento", duration: "10-15 min", description: "Bici suave + movilidad articular", videoId: "3F5n4qrAnaQ" },
          { 
            name: mesocycle >= 3 ? "Sentadilla con Barra" : "Sentadilla Goblet/Frontal", 
            sets: prog.squatSets, 
            reps: prog.squatReps, 
            rest: "90-120s", 
            description: `Peso ${prog.squatWeight}. ${mesocycle >= 5 ? 'Explosión concéntrica máxima.' : 'Técnica perfecta.'}`, 
            videoId: mesocycle >= 3 ? "ultWZbUMPL8" : "MeIiIdhvXT4",
            tips: mesocycle >= 5 ? "Baja controlado, explota arriba lo más rápido posible." : "Mantén core activado, rodillas alineadas con pies."
          },
          { 
            name: "Peso Muerto Rumano", 
            sets: prog.rdlSets, 
            reps: prog.rdlReps, 
            rest: "90-120s", 
            description: mesocycle <= 2 ? "Énfasis excéntrico lento (3-4s)" : "Controlado, conexión isquios-glúteos", 
            videoId: "2SHsk9AzdjA",
            tips: "Espalda recta siempre. Siente el estiramiento en isquiotibiales."
          },
          { 
            name: mesocycle >= 3 ? "Zancadas con Peso" : "Prensa de Piernas", 
            sets: 3, 
            reps: mesocycle >= 3 ? 10 : 15, 
            rest: "60-90s", 
            description: "Rango completo, movimiento controlado", 
            videoId: mesocycle >= 3 ? "QOVaHwm-Q6U" : "IZxyjW7MPJQ",
            tips: mesocycle >= 3 ? "Mantén torso erguido, rodilla no pasa la punta del pie." : "Empuja con todo el pie, no solo dedos."
          },
          { 
            name: mesocycle >= 4 ? "Curl Nórdico" : "Plancha Frontal", 
            sets: 3, 
            reps: mesocycle >= 4 ? "6-10" : prog.plankTime, 
            rest: "60s", 
            description: mesocycle >= 4 ? "Negativo lento - clave para prevenir lesiones" : "Core activado, línea recta", 
            videoId: mesocycle >= 4 ? "XiLkdUchrow" : "pSHjTRCQxIw",
            tips: mesocycle >= 4 ? "Baja lo más lento posible (5-10s). Usa banda si necesitas." : "Codos bajo hombros, glúteos apretados."
          },
          { name: "Plancha Lateral", sets: 3, reps: `${prog.plankTime} cada lado`, rest: "45s", description: "Cadera elevada", videoId: "K2VljzCC16g" },
          { 
            name: mesocycle >= 3 ? "Core Pesado (Rueda Abdominal)" : "Puente de Glúteo", 
            sets: 3, 
            reps: mesocycle >= 3 ? 10 : 15, 
            rest: "60s", 
            videoId: mesocycle >= 3 ? "6JBxs6V-T1g" : "OUgsJ8-Vi0E",
            tips: mesocycle >= 3 ? "Mantén espalda neutral, no hiperextensiones." : "Aprieta glúteos arriba 2s."
          },
          { name: "Estiramiento", duration: "10-12 min", description: "Énfasis cadena posterior", videoId: "g_tea8ZNk5A" }
        ]
      },
      tuesday: {
        name: "Post-Fútbol: Preventivo",
        type: "recovery",
        description: "Después de entrenamiento de fútbol",
        exercises: [
          { 
            name: "Copenhagen Plank", 
            sets: 3, 
            reps: `${prog.copenhagenTime} cada lado`, 
            rest: "60s", 
            description: "CLAVE prevención lesiones aductores", 
            videoId: "1Hcv30EWXDc",
            tips: "Si es muy difícil, apoya la rodilla de abajo. Mantén cuerpo recto."
          },
          { 
            name: "Monster Walks + Clamshells", 
            sets: 3, 
            reps: "12-15 cada", 
            rest: "45s", 
            description: "Activación glúteo medio y rotadores externos", 
            videoId: "Jjzjz7zCWzs",
            tips: "Banda de resistencia media-alta. Mantén tensión constante."
          },
          { 
            name: mesocycle >= 3 ? "Dead Bug + Bird Dog" : "Dead Bug", 
            sets: 3, 
            reps: "12 cada lado", 
            rest: "45s", 
            description: "Control anti-extensión y anti-rotación del core", 
            videoId: "g_BYB0R-4Ws",
            tips: "Espalda SIEMPRE pegada al suelo. Movimientos lentos."
          },
          { name: "Estiramiento Completo", duration: "15 min", description: "Cuádriceps, isquios, aductores, hip flexores", videoId: "qULTwquOuT4" }
        ]
      },
      wednesday: {
        name: mesocycle <= 2 ? "Velocidad/Coordinación" : mesocycle <= 4 ? "Potencia y Velocidad" : "Velocidad Máxima + RSA",
        type: "speed",
        exercises: [
          { name: "Calentamiento Dinámico", duration: "15-20 min", description: "Movilidad activa + activación neuromuscular", videoId: "y5CJ9hVDRIo" },
          { 
            name: "Skipping Técnico", 
            sets: mesocycle <= 2 ? 3 : 4, 
            reps: "20-30s", 
            rest: "45s", 
            description: mesocycle <= 2 ? "Bajo y alto" : "Alto + A-Skips", 
            videoId: "qzC-wMNnvDY",
            tips: "Máxima frecuencia manteniendo técnica. Brazos activos."
          },
          { 
            name: mesocycle >= 3 ? "Pliometría" : "Escalera de Agilidad", 
            sets: mesocycle >= 3 ? 4 : 4, 
            reps: mesocycle >= 3 ? "5-6 por ejercicio" : "1 serie completa",
            rest: mesocycle >= 3 ? "2-3 min" : "60s", 
            description: mesocycle >= 3 ? "Box jumps, broad jumps, saltos laterales" : "Patrones variados de pies", 
            videoId: mesocycle >= 3 ? "NBY9-kTuHEk" : "r5_z3gKBu1k",
            tips: mesocycle >= 3 ? "MÁXIMA explosividad. Aterrizajes perfectos." : "Velocidad y precisión de pies."
          },
          { 
            name: mesocycle >= 5 ? "Sprints Máximos RSA" : mesocycle >= 3 ? "Sprints y Cambios Dirección" : "Saltos de Cajón",
            sets: mesocycle >= 5 ? 6 : mesocycle >= 3 ? 8 : 3,
            reps: mesocycle >= 5 ? "3x10m / 10s desc" : mesocycle >= 3 ? "15-20m" : "6-8",
            rest: mesocycle >= 5 ? "2 min entre series" : mesocycle >= 3 ? "3-4 min" : "90s",
            description: mesocycle >= 5 ? "Repeated Sprint Ability - simulación de partido" : mesocycle >= 3 ? "Máxima velocidad + agilidad" : "Enfoque en aterrizaje perfecto",
            videoId: mesocycle >= 5 ? "Tp91lYTu7Sc" : mesocycle >= 3 ? "qzC-wMNnvDY" : "NBY9-kTuHEk",
            tips: mesocycle >= 5 ? "100% en cada sprint. Técnica perfecta incluso fatigado." : mesocycle >= 3 ? "Aceleraciones explosivas, desaceleraciones controladas." : "Silencioso = buena técnica."
          },
          { 
            name: mesocycle <= 2 ? "Bici Intervalos" : "Medicine Ball Explosivo",
            sets: mesocycle <= 2 ? 5 : 4,
            reps: mesocycle <= 2 ? "1min/1min" : "8-10 por ejercicio",
            description: mesocycle <= 2 ? "Cardiovascular intervalado" : "Slams, lanzamientos rotacionales, overhead throws",
            videoId: "Tp91lYTu7Sc",
            tips: mesocycle <= 2 ? "Intenso = 85-90%" : "Máxima velocidad en cada lanzamiento."
          },
          { name: "Core Rotacional", sets: 3, reps: "12-15", description: mesocycle >= 3 ? "Russian twists, woodchoppers" : "Bird dog, dead bug", videoId: "wiFNA3sqjCA" },
          { name: "Estiramiento", duration: "10 min", description: "Enfriamiento", videoId: "g_tea8ZNk5A" }
        ]
      },
      thursday: {
        name: "Post-Fútbol: Movilidad y Recuperación",
        type: "recovery",
        description: "Después de entrenamiento de fútbol",
        exercises: [
          { 
            name: "Movilidad de Cadera", 
            duration: "10-15 min", 
            description: "90/90, cossack squat, círculos, hip airplanes", 
            videoId: "7j5y4K7wXdM",
            tips: "Busca amplitud progresivamente. Sin dolor agudo."
          },
          { 
            name: "Foam Roller + Liberación Miofascial", 
            duration: "15-20 min", 
            description: "IT band, cuádriceps, aductores, pantorrillas, glúteos", 
            videoId: "vDYnGMwFzpE",
            tips: "Rueda MUY lento. Pausa 30-60s en puntos tensos."
          },
          { 
            name: "Estiramiento Pasivo Profundo", 
            duration: "15-20 min", 
            description: "Mantén cada posición 60-90s", 
            videoId: "qULTwquOuT4",
            tips: "Respiración profunda. Relájate en cada estiramiento."
          }
        ]
      },
      friday: {
        name: mesocycle >= 5 && weekNum % 2 === 1 ? "Activación Neural Ligera" : "Descanso Completo",
        type: "rest",
        exercises: [
          { 
            name: mesocycle >= 5 && weekNum % 2 === 1 ? "Activación Pre-Partido" : "Descanso Total o Caminata",
            duration: mesocycle >= 5 && weekNum % 2 === 1 ? "15-20 min" : "20-30 min opcional",
            description: mesocycle >= 5 && weekNum % 2 === 1 ? "Saltos ligeros, sprints 80%, movilidad" : "Recuperación activa muy suave",
            tips: mesocycle >= 5 && weekNum % 2 === 1 ? "CALIDAD sobre cantidad. Despierta el sistema nervioso." : "Prioriza descanso. Si caminas, pace muy relajado."
          }
        ]
      },
      saturday: {
        name: "Descanso",
        type: "rest",
        description: "Preparación mental y física para partido",
        exercises: [
          { 
            name: "Descanso Completo",
            description: "Visualización mental del partido. Hidratación. Alimentación estratégica.",
            tips: "Carbohidratos complejos hoy. Duerme 8-9 horas. Mentalízate positivo."
          }
        ]
      },
      sunday: {
        name: "PARTIDO OFICIAL",
        type: "match",
        exercises: [
          { 
            name: "Calentamiento Pre-Partido",
            duration: "20-30 min",
            description: "Movilidad dinámica, sprints progresivos, activaciones",
            tips: "Empieza suave, termina a 90%. Último sprint 5 min antes de empezar."
          },
          { 
            name: "PARTIDO",
            description: "¡Deja todo en la cancha! Aplica lo entrenado.",
            tips: "Concentración, intensidad, disfruta el momento."
          },
          { 
            name: "Recuperación Post-Partido", 
            duration: "15-20 min", 
            description: "Estiramiento suave + trote ligero + hidratación + nutrición", 
            videoId: "g_tea8ZNk5A",
            tips: "Carbohidratos + proteína INMEDIATAMENTE (dentro de 30-60 min)."
          }
        ]
      }
    }
  };
};

// Generate all 24 weeks
TRAINING_DATA.weeks = {};
for (let i = 1; i <= 24; i++) {
  let mesocycle;
  if (i <= 4) mesocycle = 1;
  else if (i <= 8) mesocycle = 2;
  else if (i <= 12) mesocycle = 3;
  else if (i <= 16) mesocycle = 4;
  else if (i <= 20) mesocycle = 5;
  else mesocycle = 6;
  
  TRAINING_DATA.weeks[i] = createWeekTemplate(i, mesocycle);
}

export default function TrainingApp() {
  const [currentWeek, setCurrentWeek] = useState(1);
  const [currentDay, setCurrentDay] = useState('monday');
  const [completedExercises, setCompletedExercises] = useState({});
  const [showExerciseDetail, setShowExerciseDetail] = useState(null);
  const [view, setView] = useState('calendar');

  useEffect(() => {
    const saved = localStorage.getItem('trainingProgress');
    if (saved) {
      try { setCompletedExercises(JSON.parse(saved)); } 
      catch (e) { console.error('Error loading:', e); }
    }
  }, []);

  useEffect(() => {
    localStorage.setItem('trainingProgress', JSON.stringify(completedExercises));
  }, [completedExercises]);

  const toggleExerciseComplete = (week, day, exerciseIndex) => {
    const key = `${week}-${day}-${exerciseIndex}`;
    setCompletedExercises(prev => ({ ...prev, [key]: !prev[key] }));
  };

  const getCurrentMesocycle = () => TRAINING_DATA.mesocycles.find(m => m.weeks.includes(currentWeek));

  const getDayName = (dayKey) => {
    const names = { monday: 'Lunes', tuesday: 'Martes', wednesday: 'Miércoles', thursday: 'Jueves', friday: 'Viernes', saturday: 'Sábado', sunday: 'Domingo' };
    return names[dayKey];
  };

  const getTypeColor = (type) => {
    const colors = { gym: 'from-blue-500 to-blue-600', recovery: 'from-green-500 to-green-600', speed: 'from-purple-500 to-purple-600', rest: 'from-gray-400 to-gray-500', match: 'from-red-500 to-red-600' };
    return colors[type] || 'from-gray-500 to-gray-600';
  };

  const getTypeIcon = (type) => {
    const icons = { gym: Dumbbell, recovery: Heart, speed: TrendingUp, rest: Clock, match: Trophy };
    return icons[type] || Dumbbell;
  };

  const weekData = TRAINING_DATA.weeks[currentWeek];
  const mesocycle = getCurrentMesocycle();

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white">
      <header className="sticky top-0 z-50 bg-slate-900/95 backdrop-blur-sm border-b border-slate-700/50">
        <div className="max-w-6xl mx-auto px-4 py-4">
          <div className="flex items-center justify-between">
            <div>
              <h1 className="text-2xl font-bold bg-gradient-to-r from-blue-400 to-purple-400 bg-clip-text text-transparent">
                Plan Fútbol Pro ⚽
              </h1>
              <p className="text-sm text-slate-400 mt-1">
                {mesocycle?.name} • Semana {currentWeek}/24
              </p>
            </div>
            <div className="flex gap-2">
              <button onClick={() => setView('calendar')} className={`p-2 rounded-lg transition ${view === 'calendar' ? 'bg-blue-500' : 'bg-slate-700 hover:bg-slate-600'}`}>
                <Calendar size={20} />
              </button>
              <button onClick={() => setView('stats')} className={`p-2 rounded-lg transition ${view === 'stats' ? 'bg-blue-500' : 'bg-slate-700 hover:bg-slate-600'}`}>
                <TrendingUp size={20} />
              </button>
            </div>
          </div>

          <div className="flex items-center gap-3 mt-4">
            <button onClick={() => setCurrentWeek(Math.max(1, currentWeek - 1))} disabled={currentWeek === 1} className="p-2 rounded-lg bg-slate-700 hover:bg-slate-600 disabled:opacity-30 transition">
              <ChevronLeft size={20} />
            </button>
            <div className="flex-1 h-2 bg-slate-700 rounded-full overflow-hidden">
              <div className="h-full bg-gradient-to-r from-blue-500 to-purple-500 transition-all duration-500" style={{ width: `${(currentWeek / 24) * 100}%` }} />
            </div>
            <button onClick={() => setCurrentWeek(Math.min(24, currentWeek + 1))} disabled={currentWeek === 24} className="p-2 rounded-lg bg-slate-700 hover:bg-slate-600 disabled:opacity-30 transition">
              <ChevronRight size={20} />
            </button>
          </div>
        </div>
      </header>

      <main className="max-w-6xl mx-auto px-4 py-6">
        {view === 'calendar' && weekData && (
          <div className="space-y-6">
            <div className="p-6 rounded-2xl" style={{ background: `linear-gradient(135deg, ${mesocycle?.color}20 0%, ${mesocycle?.color}10 100%)`, border: `1px solid ${mesocycle?.color}40` }}>
              <h2 className="text-xl font-bold mb-2">{mesocycle?.name}</h2>
              <p className="text-slate-300">{mesocycle?.description}</p>
              <div className="flex gap-2 mt-3 flex-wrap">
                {mesocycle?.weeks.map(w => (
                  <button key={w} onClick={() => setCurrentWeek(w)} className={`px-3 py-1 rounded-lg text-sm font-medium transition ${currentWeek === w ? 'bg-white text-slate-900' : 'bg-slate-700/50 hover:bg-slate-700'}`}>
                    S{w}
                  </button>
                ))}
              </div>
            </div>

            <div className="grid md:grid-cols-2 gap-4">
              {Object.entries(weekData.days).map(([dayKey, dayData]) => {
                const TypeIcon = getTypeIcon(dayData.type);
                const completedCount = dayData.exercises.filter((_, idx) => completedExercises[`${currentWeek}-${dayKey}-${idx}`]).length;
                const totalExercises = dayData.exercises.length;
                const isComplete = completedCount === totalExercises;

                return (
                  <button key={dayKey} onClick={() => { setCurrentDay(dayKey); setView('workout'); }} className={`p-5 rounded-xl bg-gradient-to-br ${getTypeColor(dayData.type)} hover:scale-[1.02] transition-all duration-200 text-left group relative overflow-hidden`}>
                    <div className="absolute inset-0 bg-white opacity-0 group-hover:opacity-10 transition" />
                    <div className="flex items-start justify-between mb-3">
                      <div>
                        <div className="text-sm font-medium opacity-90 mb-1">{getDayName(dayKey)}</div>
                        <div className="text-lg font-bold">{dayData.name}</div>
                      </div>
                      <TypeIcon size={24} className="opacity-80" />
                    </div>
                    {dayData.description && <p className="text-sm opacity-80 mb-3">{dayData.description}</p>}
                    <div className="flex items-center justify-between">
                      <div className="text-sm font-medium">{completedCount}/{totalExercises} ejercicios</div>
                      {isComplete && <CheckCircle2 size={20} className="text-white" />}
                    </div>
                    <div className="mt-3 h-1.5 bg-black/20 rounded-full overflow-hidden">
                      <div className="h-full bg-white transition-all duration-300" style={{ width: `${(completedCount / totalExercises) * 100}%` }} />
                    </div>
                  </button>
                );
              })}
            </div>

            <div className="p-5 rounded-xl bg-yellow-500/10 border border-yellow-500/30">
              <div className="flex gap-3">
                <Info size={20} className="text-yellow-400 flex-shrink-0 mt-0.5" />
                <div>
                  <h3 className="font-bold text-yellow-400 mb-2">⚠️ Recordatorios Críticos</h3>
                  <ul className="text-sm text-slate-300 space-y-1">
                    <li>• DOLOR ≠ Fatiga → Si duele articulación, PARA inmediatamente</li>
                    <li>• Hidratación: 3+ litros/día (más en días de doble sesión)</li>
                    <li>• Sueño: 7-9 horas NO NEGOCIABLES</li>
                    <li>• Post-partido: Carbs + Proteína en 60 min</li>
                    <li>• NUNCA gym piernas día antes de partido</li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        )}

        {view === 'workout' && weekData && (
          <div className="space-y-4">
            <button onClick={() => setView('calendar')} className="flex items-center gap-2 text-slate-400 hover:text-white transition">
              <ChevronLeft size={20} />Volver al calendario
            </button>

            <div className={`p-6 rounded-2xl bg-gradient-to-br ${getTypeColor(weekData.days[currentDay].type)}`}>
              <div className="flex items-center justify-between">
                <div>
                  <div className="text-sm font-medium opacity-90 mb-1">{getDayName(currentDay)} • Semana {currentWeek}</div>
                  <h2 className="text-2xl font-bold">{weekData.days[currentDay].name}</h2>
                  {weekData.days[currentDay].description && <p className="mt-2 opacity-90">{weekData.days[currentDay].description}</p>}
                </div>
                {React.createElement(getTypeIcon(weekData.days[currentDay].type), { size: 40, className: "opacity-70" })}
              </div>
            </div>

            <div className="space-y-3">
              {weekData.days[currentDay].exercises.map((exercise, idx) => {
                const isCompleted = completedExercises[`${currentWeek}-${currentDay}-${idx}`];
                const isDetailOpen = showExerciseDetail === idx;

                return (
                  <div key={idx} className={`bg-slate-800 rounded-xl overflow-hidden border-2 transition ${isCompleted ? 'border-green-500' : 'border-slate-700'}`}>
                    <div className="p-4">
                      <div className="flex items-start gap-3">
                        <button onClick={() => toggleExerciseComplete(currentWeek, currentDay, idx)} className="flex-shrink-0 mt-1">
                          {isCompleted ? <CheckCircle2 size={24} className="text-green-500" /> : <Circle size={24} className="text-slate-600" />}
                        </button>

                        <div className="flex-1 min-w-0">
                          <h3 className="font-bold text-lg mb-1">{exercise.name}</h3>
                          <div className="flex flex-wrap gap-2 mb-2 text-sm">
                            {exercise.sets && <div className="px-2 py-1 bg-blue-500/20 text-blue-300 rounded">{exercise.sets} series</div>}
                            {exercise.reps && <div className="px-2 py-1 bg-purple-500/20 text-purple-300 rounded">{exercise.reps} reps</div>}
                            {exercise.rest && <div className="px-2 py-1 bg-orange-500/20 text-orange-300 rounded">⏱️ {exercise.rest}</div>}
                            {exercise.duration && <div className="px-2 py-1 bg-green-500/20 text-green-300 rounded">⏱️ {exercise.duration}</div>}
                          </div>
                          <p className="text-slate-300 text-sm">{exercise.description}</p>
                        </div>

                        <button onClick={() => setShowExerciseDetail(isDetailOpen ? null : idx)} className="flex-shrink-0 p-2 hover:bg-slate-700 rounded-lg transition">
                          {exercise.videoId ? <Play size={20} className="text-blue-400" /> : <Info size={20} />}
                        </button>
                      </div>
                    </div>

                    {isDetailOpen && (
                      <div className="border-t border-slate-700 bg-slate-900/50">
                        {exercise.videoId && (
                          <div className="p-4">
                            <h4 className="font-semibold mb-3 text-blue-400 flex items-center gap-2">
                              <Play size={18} />
                              Video Tutorial
                            </h4>
                            <div className="aspect-video bg-black rounded-lg overflow-hidden">
                              <iframe 
                                width="100%" 
                                height="100%" 
                                src={`https://www.youtube.com/embed/${exercise.videoId}?rel=0`}
                                title={exercise.name}
                                frameBorder="0"
                                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                                allowFullScreen
                              />
                            </div>
                          </div>
                        )}
                        {exercise.tips && (
                          <div className="p-4 border-t border-slate-700">
                            <h4 className="font-semibold mb-2 text-green-400">💡 Tips Importantes</h4>
                            <p className="text-slate-300 text-sm leading-relaxed">{exercise.tips}</p>
                          </div>
                        )}
                      </div>
                    )}
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {view === 'stats' && (
          <div className="space-y-6">
            <h2 className="text-2xl font-bold">📊 Estadísticas y Progreso</h2>
            <div className="grid md:grid-cols-3 gap-4">
              <div className="p-6 bg-gradient-to-br from-blue-500/20 to-blue-600/20 rounded-xl border border-blue-500/30">
                <div className="text-3xl font-bold mb-1">{currentWeek}/24</div>
                <div className="text-slate-300">Semanas Completadas</div>
              </div>
              <div className="p-6 bg-gradient-to-br from-green-500/20 to-green-600/20 rounded-xl border border-green-500/30">
                <div className="text-3xl font-bold mb-1">{Object.keys(completedExercises).filter(k => completedExercises[k]).length}</div>
                <div className="text-slate-300">Ejercicios Completados</div>
              </div>
              <div className="p-6 bg-gradient-to-br from-purple-500/20 to-purple-600/20 rounded-xl border border-purple-500/30">
                <div className="text-3xl font-bold mb-1">{Math.round((currentWeek / 24) * 100)}%</div>
                <div className="text-slate-300">Progreso Total</div>
              </div>
            </div>

            <div className="space-y-3">
              <h3 className="text-xl font-bold">Progreso por Mesociclo</h3>
              {TRAINING_DATA.mesocycles.map(meso => {
                const isCompleted = currentWeek > meso.weeks[meso.weeks.length - 1];
                const isCurrent = meso.weeks.includes(currentWeek);
                return (
                  <div key={meso.id} className={`p-4 rounded-xl border transition ${isCurrent ? 'bg-slate-800 border-slate-600' : isCompleted ? 'bg-green-500/10 border-green-500/30' : 'bg-slate-900 border-slate-700'}`}>
                    <div className="flex items-center justify-between mb-2">
                      <div>
                        <div className="font-bold">{meso.name}</div>
                        <div className="text-sm text-slate-400">Semanas {meso.weeks[0]}-{meso.weeks[meso.weeks.length - 1]}</div>
                      </div>
                      {isCompleted && <CheckCircle2 size={24} className="text-green-500" />}
                    </div>
                    <div className="h-2 bg-slate-700 rounded-full overflow-hidden">
                      <div className="h-full bg-gradient-to-r from-blue-500 to-purple-500 transition-all" style={{ width: isCompleted ? '100%' : isCurrent ? '50%' : '0%' }} />
                    </div>
                  </div>
                );
              })}
            </div>

            <div className="p-6 bg-gradient-to-br from-yellow-500/10 to-orange-500/10 rounded-xl border border-yellow-500/30">
              <h3 className="font-bold text-yellow-400 mb-3 flex items-center gap-2">
                <Trophy size={20} />Mantén el Ritmo
              </h3>
              <ul className="space-y-2 text-sm text-slate-300">
                <li>✅ Registra nivel de fatiga semanal (1-10)</li>
                <li>✅ Fatiga {'>'} 7 dos semanas → Semana de descarga</li>
                <li>✅ Duerme 7-9 horas/noche</li>
                <li>✅ Hidratación: 3+ litros/día</li>
                <li>✅ Dolor articular → Descansa y evalúa</li>
              </ul>
            </div>
          </div>
        )}
      </main>

      <footer className="mt-12 pb-8 text-center text-slate-500 text-sm">
        <p>🏆 Plan de Entrenamiento Fútbol Pro • 24 Semanas</p>
        <p className="mt-1">Escucha tu cuerpo • Prevención primero • Disfruta el proceso 💪⚽</p>
      </footer>
    </div>
  );
}

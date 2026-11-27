<!DOCTYPE html>
<html lang="en">
<head>
<script>
document.addEventListener("DOMContentLoaded",()=>{
  document.title="Renaissance Training Log";
  const st=document.createElement("style");
  st.textContent=".title{font-size:36px;font-weight:600;margin:0;letter-spacing:-.02em}.subtitle{font-size:17px;font-weight:500;color:var(--mute);margin:4px 0 24px;letter-spacing:.12em;text-transform:uppercase}";
  document.head.appendChild(st);
  const h=document.querySelector("h1");
  h.className="title";
  h.textContent="Renaissance";
  const s=document.createElement("h2");
  s.className="subtitle";
  s.textContent="Training Log";
  h.after(s);
});
</script>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Workout Planner</title>
<style>
:root{--bg:#f3ede4;--card:#fff;--ink:#111;--mute:#6b6862;--line:#e4ddd1;--acc:#111}
@media(prefers-color-scheme:dark){:root{--bg:#f3ede4}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;letter-spacing:.01em;-webkit-font-smoothing:antialiased}
.wrap{max-width:640px;margin:0 auto;padding:28px 16px 60px}
.eyebrow{font-size:11px;letter-spacing:.22em;text-transform:uppercase;color:var(--mute);margin:0 0 6px}
h1{font-size:28px;font-weight:600;margin:0 0 22px;letter-spacing:-.01em}
.tabs{display:flex;gap:6px;overflow-x:auto;padding-bottom:6px;margin-bottom:18px}
.tab{flex:1;min-width:46px;border:1px solid var(--line);background:#faf7f2;color:var(--mute);padding:10px 0;border-radius:12px;font:inherit;font-size:12px;font-weight:600;cursor:pointer;letter-spacing:.05em}
.tab.on{background:var(--ink);color:#fff;border-color:var(--ink)}
.tab.today:not(.on){border-color:var(--ink);color:var(--ink)}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:22px;box-shadow:0 6px 24px rgba(40,30,10,.06);margin-bottom:16px}
.card h2{margin:0 0 4px;font-size:21px;font-weight:600}
.sub{margin:0;color:var(--mute);font-size:13px;line-height:1.5}
.bar{height:4px;background:var(--line);border-radius:4px;margin-top:16px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--ink);transition:width .35s}
.count{font-size:12px;color:var(--mute);margin-top:8px}
.sec{font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--mute);margin:0 0 6px}
label.row{display:flex;align-items:center;gap:14px;padding:14px 2px;border-bottom:1px solid var(--line);cursor:pointer}
label.row:last-child{border-bottom:0}
input[type=checkbox]{appearance:none;-webkit-appearance:none;width:22px;height:22px;border:1.5px solid #b9b2a5;border-radius:7px;margin:0;flex:none;display:grid;place-items:center;background:#fff;cursor:pointer;transition:.15s}
input[type=checkbox]:checked{background:var(--ink);border-color:var(--ink)}
input[type=checkbox]:checked::after{content:"";width:6px;height:11px;border:solid #fff;border-width:0 2px 2px 0;transform:rotate(45deg) translate(-1px,-1px)}
.nm{flex:1;font-size:15px;line-height:1.35}
.dose{font-size:13px;color:var(--mute);white-space:nowrap}
input:checked ~ .nm{color:#a7a298;text-decoration:line-through}
.rest{text-align:center;padding:34px 10px}
.rest h2{font-size:24px}
.ov{position:fixed;inset:0;background:rgba(17,17,17,.5);display:none;align-items:center;justify-content:center;padding:20px;z-index:9;backdrop-filter:blur(3px)}
.ov.show{display:flex}
.modal{background:#fff;border-radius:22px;max-width:380px;width:100%;padding:36px 28px 28px;text-align:center;box-shadow:0 20px 60px rgba(0,0,0,.25);animation:up .35s ease}
@keyframes up{from{transform:translateY(14px);opacity:0}to{transform:none;opacity:1}}
.modal .eyebrow{margin-bottom:18px}
.word{font-size:34px;font-weight:600;letter-spacing:-.01em;margin:0 0 14px}
.def{font-size:16px;line-height:1.6;color:#3a3833;margin:0 0 26px}
.btn{background:var(--ink);color:#fff;border:0;border-radius:12px;padding:13px 30px;font:inherit;font-size:14px;font-weight:600;cursor:pointer}
.foot{text-align:center;font-size:11px;color:var(--mute);margin-top:18px}
.foot a{color:inherit;cursor:pointer;text-decoration:underline}
</style>
</head>
<body>
<div class="wrap">
  <p class="eyebrow" id="date"></p>
  <h1>Workout Planner</h1>
  <div class="tabs" id="tabs"></div>
  <div id="view"></div>
  <p class="foot"><a id="reset">Reset this day</a></p>
</div>

<div class="ov" id="ov">
  <div class="modal">
    <p class="eyebrow">Workout Complete</p>
    <h3 class="word" id="mw"></h3>
    <p class="def" id="md"></p>
    <button class="btn" id="mc">Close</button>
  </div>
</div>

<script>
/* ===== WORD LIST =====
   One per line, format  Word: definition
   Paste the remainder of your full list below; it is parsed automatically. */
const RAW = `Pygmalion Effect: When high expectations from others actually lead you to perform better.
Amor Fati: Loving your fate—fully accepting everything that happens in life, good or bad, as necessary.
Ataraxia: A state of deep, unshakeable calm where nothing can disturb your peace of mind.
Metanoia: A profound, life-changing shift in how you think, feel, and see the world.
Autotelic: Doing something purely for the joy of doing it, rather than for a reward or outside validation.
Eudaimonia: True human flourishing; the deep happiness that comes from living a meaningful, virtuous life.
Catharsis: The emotional relief you feel after finally letting out pent-up feelings, like having a good cry.
Hubris: Dangerous overconfidence or arrogance that usually leads to a downfall.
Resilience: The ability to bounce back quickly after facing tough times or setbacks.
Ikigai: Your "reason for being"—the sweet spot where what you love, what you're good at, what the world needs, and what pays you all meet.
Rhapsody: An intense, overflowing burst of pure enthusiasm or joy.
Sonder: The sudden realization that every random stranger passing by has a life just as vivid, messy, and complex as yours.
Petrichor: That fresh, earthy smell in the air right after rain falls on dry ground.
Vellichor: The quiet, nostalgic feeling you get when walking through an old, used bookstore.
Meraki: Putting your absolute heart, soul, and creativity into whatever you are making or doing.
Chrysalis: A sheltered, transitional phase where you are quietly growing and changing before emerging stronger.
Evocative: Something that instantly brings strong memories, images, or emotions to mind.
Ineffable: Something so huge, beautiful, or intense that words just can't do it justice.
Luminous: Glowing brightly; shining with light or inspiration.
Resonant: Something that strikes a deep chord with you and lingers in your mind.
Tenacity: Stubborn determination; refusing to let go of a goal no matter how hard it gets.
Resolve: A firm, locked-in decision to see something through.
Audacity: The guts to take bold, surprising risks (or sometimes, just plain nerve).
Impetus: The initial push or spark of energy that gets things moving.
Momentum: The unstoppable forward speed and energy you build up once you get going.
Catalyst: A person or event that sparks a major, rapid change.
Fortitude: Quiet mental toughness and courage when dealing with pain or hard times.
Vigor: Strong physical and mental energy, health, and enthusiasm.
Mettle: Your true grit and spirit when tested under pressure.
Drive: A powerful inner hunger to achieve your goals.
Ephemeral: Lasting for only a brief, fleeting moment.
Numinous: Having a mysterious, spiritual, or awe-inspiring quality that feels bigger than yourself.
Liminal: Being in the "in-between" stage—standing on the threshold between what was and what's next.
Synergy: When two or more people or things work together to create something way better than they could alone.
Paradox: Something that seems completely contradictory at first, yet turns out to be true.
Zenith: The absolute highest peak of success, power, or achievement.
Nadir: The absolute lowest point or rock bottom.
Stoicism: Staying calm, self-controlled, and unbothered by things outside your control, without complaining.
Teleology: The idea that things exist for a specific ultimate purpose or end goal.
Pragmatism: Focusing on what actually works in the real world rather than just theories or ideals.
Pugnacious: Quick to argue, challenge, or pick a fight.
Indomitable: Impossible to break, defeat, or discourage.
Valiant: Showing genuine bravery and determination.
Dauntless: Fearless and impossible to intimidate.
Resolute: Purposeful, firm, and completely unwavering.
Steadfast: Loyal, steady, and refusing to budge from your path.
Tireless: Working with endless energy without giving up.
Relentless: Never slowing down, easing up, or stopping until the job is done.
Unfaltering: Steady and confident without hesitating or stumbling.
Formidable: So strong, capable, or intense that it commands instant respect (or fear).
Serendipity: Happily stumbling upon something wonderful completely by accident.
Epiphany: A sudden "aha!" moment where everything clicks into place.
Wonder: A feeling of pure amazement and curiosity at something extraordinary.
Sublime: So breathtakingly great or beautiful that it leaves you in awe.
Panacea: A cure-all solution for every problem.
Nebulous: Hazy, vague, or not clearly defined yet.
Halcyon: Looking back on a past time that felt completely peaceful, golden, and happy.
Solace: Comfort and peace when you are feeling sad or stressed.
Alacrity: Eager, cheerful readiness to jump into action.
Integrity: Doing the right thing and sticking to your morals, even when nobody is watching.
Veracity: Strict honesty and truthfulness.
Equanimity: Keeping a cool head and emotional balance during a crisis.
Magnanimity: Being big-hearted, generous, and forgiving—especially toward rivals or people with less power.
Benevolence: Genuine kindness and wanting the best for others.
Verve: Lively spirit, enthusiasm, and energy.
Gravitas: Natural weight, seriousness, and dignity that makes people take you seriously.
Sanguine: Staying genuinely optimistic and hopeful, even when things look rough.
Ascetic: Living simply with strict self-discipline, skipping luxuries to focus on higher goals.
Candid: Blunt, honest, and straightforward.
Kinetic: Full of active motion and energy.
Dynamic: Constantly evolving, energetic, and sparking change.
Mercurial: Unpredictable, lively, and quick to shift moods or ideas.
Zeal: Intense passion and energy for a cause or goal.
Fervor: Deep, burning passion and intensity.
Ardor: Warm, intense devotion or enthusiasm.
Sisu: A Finnish word for extraordinary grit—pushing forward with sheer guts when you have nothing left in the tank.
Kaizen: The Japanese philosophy of making small, continuous improvements every single day.
Wabi Sabi: Finding beauty in imperfection, impermanence, and things that are worn or incomplete.
Kintsugi: The Japanese art of repairing broken pottery with gold, treating the cracks as part of its beauty rather than hiding them.
Hiraeth: A Welsh feeling of deep homesickness for a place, time, or version of home you can't return to.
Ubuntu: An African philosophy meaning "I am because we are"—the idea that our humanity is tied to how we treat others.
Shoshin: "Beginner's mind"—approaching things with curiosity, openness, and zero ego, no matter how much you already know.
Mushin: "No mind"—a flow state where you act purely on instinct without overthinking.
Komorebi: Sunlight filtering through the leaves of trees.
Saudade: A bittersweet, nostalgic longing for someone or something you love that is far away or gone.
Kairos: The exact right, golden moment to take action.
Phoenix: A mythical bird that burns to ashes and rises again, reborn and stronger—a symbol of starting over after total failure.
Invictus: Latin for "unconquered"—staying the master of your own fate no matter what happens.
Grit: Toughness, passion, and sticking with long-term goals even when it hurts.
Moxie: Bold nerve, street-smarts, and refusing to be intimidated.
Unwavering: Steady, confident, and never second-guessing yourself.
Indefatigable: Never tiring, no matter how long the effort.`;
<script>
(window.MORE=window.MORE||[]).push(`Fluorescent: Glowing vividly and brightly.
Scintillating: Sparkling brightly, or being brilliantly clever and engaging.
Effervescent: Bubbly, lively, and full of upbeat energy.
Ebullient: Overflowing with cheerfulness and excitement.
Aeon: An unimaginably long stretch of time.
Semper: A Latin word meaning "always" or "forever."
Eternity: Time without end.
Legacy: The lasting mark or impact you leave behind on the world.
Epoch: A major, defining chapter or era in history or your life.
Continuum: A seamless flow where things gradually blend from one stage into the next.
Genesis: The very beginning or origin of something.
Apex: The very top point or peak.
Faeloria: A made-up, fantasy-sounding name with no official dictionary meaning.
Patience: Staying calm and composed while waiting or dealing with delays and frustrations.
Insanity: Total madness, or doing something wildly irrational.
Defiance: Boldly refusing to obey or back down.
Sovereignty: Having total authority and control over yourself or a nation.
Autonomy: The freedom to govern yourself and make your own choices.
Metamorphosis: A complete, dramatic transformation into something entirely new.
Triumph: A massive victory or hard-won achievement.
Aplomb: Cool, effortless self-confidence under pressure.
Fernweh: A deep ache to travel and explore faraway places you've never been.
Wanderlust: A strong, restless urge to travel the world.
Agape: Unconditional, selfless love for everyone.
Philotimo: A Greek ideal combining personal honor, pride, duty, and doing what is right for others.
Dadirri: An Indigenous Australian practice of deep, quiet inner listening and stillness.
Mudita: Taking pure joy in someone else's success or happiness without feeling jealous.
Sati: Being completely present, awake, and mindful in the current moment.
Samadhi: A state of deep, total focus reached through meditation where your mind becomes completely still.
Nirvana: A state of ultimate peace, liberation, and freedom from suffering.
Satori: A sudden flash of deep spiritual insight or awakening.
Kensho: A Zen term meaning "seeing your true nature"—an initial glimpse of enlightenment.
Zanshin: A state of relaxed, total awareness where you stay alert even after an action is finished.
Bushido: The strict samurai code of honor, loyalty, courage, and self-discipline.
Yuugen: A deep, mysterious sense of the universe's beauty that you feel rather than see directly.
Shinrin Yoku: "Forest bathing"—slowing down and soaking in the atmosphere of nature to recharge your mind and body.
Iktsuarpok: That restless excitement of waiting for someone to arrive that makes you keep checking outside.
Forelsket: The thrilling rush and euphoria of first falling in love.
Sehnsucht: A deep, aching yearning for an ideal life or happiness that feels just out of reach.
Weltschmerz: Feeling heavy-hearted or weary because the real world falls short of how you wish it could be.
Sturm Und Drang: "Storm and stress"—a period or style of intense, turbulent emotion and rebellion.
Zeitgeist: The defining mood, vibe, and ideas of a specific generation or era.
Schadenfreude: Secretly feeling a little happy when something bad happens to someone else.
Fingerspitzengefühl: Having sharp intuition and tact—knowing instinctively how to handle delicate situations.
Eudaimonic: Anything that brings deep, lasting fulfillment and purpose rather than just quick pleasure.
Arete: Living up to your highest potential and pursuing excellence in everything you do.
Phronesis: Practical street-smarts and wisdom—knowing how to make the right call in real-life situations.
Sophrosyne: Self-control, balance, and soundness of mind; knowing how to avoid extremes.
Aletheia: Uncovering the raw, hidden truth of things.
Chronos: Regular, ticking clock-time moving forward second by second.
Praxis: Putting ideas and theories into real-world action.
Techne: Practical craftsmanship, skill, and the art of making things.
Poiesis: Creating something brand new and bringing it into existence.
Logos: Logic, reason, and clear thinking.
Pathos: Deep emotion and the ability to move people's feelings.
Ethos: Your core character, credibility, and moral values.
Nous: Sharp intellect, common sense, and intuitive understanding.
Psyche: Your mind, soul, and inner emotional life.
Pneuma: Breath of life, spirit, or vital energy.
Anima: The inner feminine side of a person's psyche, or the soul.
Animus: The inner masculine side of a person's psyche, or driving spirit.
Imago: A mental blueprint of someone (often from childhood) that shapes how you view others; also the final adult stage of an insect.
Archetype: A classic, universal pattern or role model (like "the hero" or "the mentor") that shows up across cultures.
Individuation: The lifelong process of figuring out who you truly are as a unique, whole individual.`);
</script>
<script>
(window.MORE=window.MORE||[]).push(`Sublimation: Channeling raw, intense impulses (like anger or frustration) into something positive, like art, sports, or hard work.
Transcendence: Rising above ordinary limits to experience something higher.
Immanence: Being deeply present and woven into the physical world right here and now.
Apotheosis: Reaching the ultimate peak or highest possible version of something.
Ascension: Rising up to a higher level, rank, or state of mind.
Elevation: Lifting yourself or something else to a higher standard or perspective.
Exaltation: A feeling of intense joy, triumph, and spiritual uplift.
Jubilation: Loud, celebratory joy after a big win.
Euphoria: An overwhelming rush of intense happiness and excitement.
Elation: Feeling thrilled, proud, and on top of the world.
Beatitude: A state of deep, peaceful blessedness and joy.
Felicity: Pure happiness, or the knack for expressing yourself effortlessly.
Bliss: Complete, worry-free joy and contentment.
Rapture: Being completely swept away by intense joy or wonder.
Ecstasy: An overwhelming wave of pure happiness.
Transport: Being carried away by an emotion so strong you forget everything else.
Enthrallment: Being completely hooked, fascinated, and spellbound.
Captivation: Holding someone's total attention through charm or brilliance.
Fascination: Intense curiosity and attraction toward something intriguing.
Reverence: Deep, humble respect for something sacred or remarkable.
Veneration: Looking up to someone or something with deep admiration and respect.
Awe: A mix of amazement, wonder, and deep respect when facing something huge or extraordinary.
Sublimity: Greatness or beauty so vast it feels almost overwhelming.
Majesty: Impressive dignity, power, and royal beauty.
Grandeur: Magnificent scale, beauty, and impressiveness.
Splendor: Dazzling beauty and brilliance.
Magnificence: Extraordinary beauty, power, or impressiveness.
Radiance: Warm, glowing light or joy shining outward from someone.
Brilliance: Dazzling brightness, or razor-sharp talent and intelligence.
Incandescence: Glowing white-hot with light, energy, or passion.
Luminescence: Giving off a cool, steady glow without heat.
Phosphorescence: Continuing to glow softly in the dark even after the light source is gone.
Iridescence: Shifting through rainbow colors depending on the angle you look at it, like a soap bubble.
Opalescence: A soft, milky, shifting shimmer like an opal stone.
Effulgence: Shining out with brilliant, unstoppable radiance.
Refulgence: Glowing brightly and gloriously.
Lambency: A soft, gentle, flickering glow.
Resplendence: Dazzling, rich, and eye-catching beauty.
Luster: A soft, healthy sheen or glow.
Sheen: A smooth, soft shine on a surface.
Gleam: A brief, sharp flash or reflection of light.
Coruscation: A sudden, vivid flash or sparkle of light (or brilliance).
Scintillation: A quick, bright twinkle or spark; also a brilliantly witty remark.
Fulmination: A sudden, explosive flash like lightning, or speaking out fiercely against something.
Conflagration: A massive, roaring fire.
Ignition: The spark that lights a fire or kicks off an engine.
Kindling: Small twigs or sparks used to get a big fire started.
Combustion: Burning with intense heat, light, and chemical energy.
Incineration: Burning something completely to ashes.
Rebirth: Starting fresh with new life, energy, and purpose.
Renaissance: A major revival of creativity, learning, and energy after a quiet period.
Resurgence: Making a strong comeback after being down or quiet.
Revival: Bringing something back to life, strength, or popularity.
Rejuvenation: Restoring youthful energy, freshness, and vitality.
Regeneration: Regrowing, healing, and rebuilding what was damaged.
Renewal: Refreshing your energy, commitment, or outlook after a break.
Restoration: Repairing something and bringing it back to its original strength or beauty.
Redemption: Making up for past mistakes and turning things around for the better.
Absolution: Being completely freed from guilt, blame, or past burdens.
Emancipation: Breaking free from restrictions or control.
Liberation: Setting yourself or others free from limits or oppression.
Manumission: Formal release from slavery or bondage.
Deliverance: Being rescued or set free from a tough situation.
Salvation: Being saved from ruin, harm, or failure.
Providence: Timely guidance, good fortune, or smart preparation for the future.`);
</script>
<script>
(window.MORE=window.MORE||[]).push(`Seraphic: Pure, radiant, and angelic.
Celestial: Relating to the sky, stars, or heavens.
Ethereal: So delicate, light, and graceful that it feels almost otherworldly.
Empyrean: The highest, purest part of the heavens.
Astral: Relating to the stars and outer space.
Cosmic: Vast, universal, and connected to the entire universe.
Sidereal: Measured by or relating to the distant stars.
Stelliferous: Filled or sparkling with stars.
Galactic: On the massive scale of an entire galaxy.
Infinite: Having no end, edge, or limit.
Boundless: Having no boundaries; endless in potential or space.
Limitless: With zero caps or restrictions on how far you can go.
Illimitable: Impossible to measure or limit.
Unfettered: Completely free from chains, rules, or obstacles holding you back.
Unbridled: Wild, unrestrained, and holding nothing back.
Untamed: Free, natural, and refusing to be controlled.
Unconquered: Never defeated or broken.
Invincible: Too strong to ever be defeated.
Insuperable: Impossible to overcome or beat.
Insurmountable: Too huge or steep to get past.
Unassailable: Impossible to attack, shake, or defeat.
Impregnable: Built so strong that nothing can break through.
Inviolable: Sacred and impossible to break or disrespect.
Sacrosanct: Too important and valuable to ever be messed with.
Immutable: Permanent and impossible to change.
Inexorable: Unstoppable; moving forward no matter what stands in the way.
Implacable: Relentless and impossible to calm down or stop.
Unrelenting: Never giving up, slowing down, or backing off.
Unremitting: Constant and nonstop without taking a break.
Unyielding: Refusing to bend, cave in, or surrender under pressure.
Unbending: Firm, straight, and refusing to compromise on principles.
Unflinching: Facing danger or hard truths head-on without blinking or backing down.
Intrepid: Bold, fearless, and ready for adventure.
Audacious: Fearlessly daring and willing to take big risks.
Temerarious: Recklessly bold; jumping in without worrying about danger.
Venturesome: Eager to take risks and try new, challenging paths.
Chivalrous: Honorable, courteous, and protective of others.
Gallant: Brave, noble, and heroic.
Heroic: Showing extraordinary courage and selflessness.
Herculean: Requiring massive strength, stamina, and effort.
Titanic: Giant in size, strength, or impact.
Promethean: Rebelliously creative and daring—willing to break rules to bring new ideas to the world.
Atlas: Someone carrying a massive weight or responsibility on their shoulders.
Goliath: A giant, powerhouse figure or obstacle.
Colossus: Something or someone of monumental size, power, or importance.
Leviathan: A massive, unstoppable sea creature or powerhouse force.
Behemoth: Something huge and overwhelmingly powerful.
Juggernaut: A massive, unstoppable force that crushes everything in its path.
Dynamo: A non-stop powerhouse of energy and action.
Powerhouse: Someone or something packed with immense strength, talent, or energy.
Vanguard: The leaders at the very front of a new movement or breakthrough.
Pioneer: One of the very first people to explore new territory or invent a new way of doing things.
Trailblazer: Someone who carves out a brand-new path for others to follow.
Pathfinder: Someone who goes ahead to scout out the way through uncharted territory.
Harbinger: A sign or messenger announcing that something big is about to arrive.
Forerunner: Someone or something that comes first and paves the way for what follows.
Precursor: An early version or signal that leads directly to something greater.
Progenitor: The original creator, ancestor, or starting point of a line or idea.
Architect: The mastermind who designs and builds a big vision from the ground up.
Virtuoso: A master with jaw-dropping skill in music or any craft.
Maestro: A brilliant master and leader in their field.
Savant: Someone with deep, exceptional knowledge or genius in a specific area.
Polymath: A Renaissance person who is wildly knowledgeable and skilled across many different subjects.
Prodigy: Someone—especially young—born with extraordinary natural talent.`);
</script>
<script>
(window.MORE=window.MORE||[]).push(`Luminary: A brilliant leader who inspires and lights the way for others.
Paragon: The ultimate role model or shining example of a great quality.
Exemplar: A top-tier model worth copying or looking up to.
Quintessence: The purest, most concentrated form of what makes something great.
Epitome: The perfect embodiment or ultimate example of something.
Apogee: The highest point of achievement or development.
Culmination: The grand finale or peak result of long, hard work.
Pinnacle: The very top of success or achievement.
Summit: The highest peak of a mountain or your career.
Acme: The absolute peak of perfection or success.
Vertex: The highest tip or turning point.
Crest: The very top ridge of a hill or the peak of a rising wave.
Meridian: The highest point of power, prosperity, or brightness (like the sun at noon).
Solstice: A major turning point of the year (the longest or shortest day).
Equinox: A moment of perfect balance where day and night are equal.
Syzygy: A rare alignment where separate forces line up together in a straight line.
Convergence: Different paths, ideas, or people coming together to meet at one point.
Confluence: Two powerful streams flowing together into one stronger current.
Synthesis: Blending different ideas or parts together to create a brand-new whole.
Amalgamation: Combining multiple elements into one unified force.
Integration: Bringing separate pieces together so they work smoothly as one.
Harmony: Different elements working together in smooth, pleasing agreement.
Symphony: Many different parts coming together to create something grand and unified.
Euphony: Words or sounds that flow smoothly and sound great together.
Cadence: A steady, natural rhythm or flow in your voice or pace.
Rhythm: A strong, steady beat or pattern that keeps you moving.
Pulse: The steady, living beat of energy driving something forward.
Heartbeat: The central, vital force keeping everything alive and moving.
Lifeblood: The essential energy or factor that gives something its strength.
Essence: The core soul or defining quality of what makes something what it is.
Marrow: The deepest, most vital core inside something.
Core: The strong, central foundation at the heart of something.
Crux: The single most critical point that everything else hinges on.
Fulcrum: The central pivot point that gives a lever the power to lift heavy things.
Linchpin: The one key person or piece holding the entire operation together.
Cornerstone: The essential first stone that supports the entire structure.
Keystone: The central stone at the top of an arch that locks everything into place.
Bedrock: Solid, unshakeable ground you can safely build anything on.
Foundation: The solid base supporting everything you build on top of it.
Bastion: A strong fortress that fiercely protects important values or people.
Citadel: A towering fortress overlooking and defending a city.
Bulwark: A solid defensive wall protecting you from setbacks or attacks.
Aegis: Powerful protection, support, or backing.
Vigilance: Staying wide awake, watchful, and ready for anything.
Perspicacity: Being sharp-eyed and quick to see through confusion to what really matters.
Acumen: Sharp, street-smart judgment that helps you make fast, smart decisions.
Sagacity: Deep wisdom paired with sharp practical judgment.
Sapience: Deep human wisdom and insight.
Erudition: Deep, impressive knowledge gained from serious study.
Omniscience: Knowing everything there is to know.
Clairvoyance: Sharp perception; being able to see clearly beyond the obvious.
Foresight: Looking ahead and preparing for what's coming next before it happens.
Prescience: Knowing or sensing how things will play out ahead of time.
Intuition: Your gut instinct—knowing something right away without having to overanalyze it.
Instinct: Your natural, built-in gut reaction.
Spunk: Feisty courage, spirit, and determination.
Panache: Doing things with bold style, flair, and confidence.
Elan: Energetic style, enthusiasm, and effortless grace.
Brio: Lively energy, spirit, and boldness.
Gustos: Doing things with real appetite, enjoyment, and enthusiasm (plural of gusto).
Zest: Energetic excitement and real enjoyment for life.
Piquancy: A sharp, exciting spark that keeps things interesting.
Vivacity: Being lively, bright, and full of life.
Ebullience: Bubbling over with high energy and cheerfulness.
Exuberance: Unstoppable excitement, energy, and positivity.
Effusiveness: Expressing warmth, gratitude, or excitement openly without holding back.
Buoyancy: The ability to stay afloat and bounce back up—keeping a light, cheerful spirit even under pressure.
Resiliency: Your natural ability to recover fast and adapt when knocked down.`);
</script>
<script>
(window.MORE=window.MORE||[]).push(`Elasticity: Being flexible enough to stretch under stress and snap right back into shape.
Adaptability: Adjusting smoothly when plans or conditions suddenly change.
Versatility: Having a wide range of skills so you can handle almost any challenge.
Ingenuity: Cleverness and creativity in inventing smart solutions.
Resourcefulness: Finding clever ways to make things work using whatever you have on hand.
Inventiveness: Constantly coming up with fresh, original ideas.
Originality: Being authentic, creative, and refusing to just copy everyone else.
Authenticity: Being genuinely yourself without faking it.
Genuineness: Being real, honest, and sincere.
Sincerity: Meaning what you say and acting without fake motives.
Probity: Rock-solid honesty and strong moral character.
Rectitude: Straightforward moral goodness and doing what is right.
Uprightness: Standing tall with honesty, responsibility, and good character.
Nobility: Having high moral character, generosity, and dignity.
Chivalry: Acting with honor, courage, and respect toward others.
Altruism: Helping others selflessly without expecting anything in return.
Philanthropy: Generously giving your time, effort, or resources to improve the world.
Munificence: Extreme, big-hearted generosity.
Largesse: Generously sharing wealth, gifts, or kindness with others.
Clemency: Showing mercy and forgiveness instead of harshness.
Forbearance: Holding back anger and staying patient when someone tests your limits.
Longanimity: Quietly enduring tough times or provocations with patience and strength.
Composure: Staying calm, collected, and in control of yourself.
Sangfroid: Staying ice-cool and steady in high-stress or dangerous moments.
Poise: Graceful confidence, balance, and dignity under pressure.
Self Possession: Keeping complete control over your emotions and actions, no matter what happens.
Equilibrium: A steady state of balance where nothing throws you off center.
Homeostasis: Your body and mind's natural ability to keep things balanced and steady despite outside changes.
Serenity: Deep, untroubled peace and calm.
Tranquility: Quiet, peaceful stillness free from stress.
Placidity: Calm, smooth, and unbothered peace.
Quiescence: A quiet state of rest and stillness before new energy builds up.
Stillness: Complete calm without noise or restless movement.
Silence: Total quiet that gives your mind space to breathe.
Solitude: Being peacefully alone with your own thoughts by choice (not loneliness).
Contemplation: Taking quiet time to think deeply and thoughtfully about life.
Introspection: Looking inward to understand your own thoughts, feelings, and motives.
Reflection: Looking back thoughtfully on your experiences to learn and grow from them.
Meditation: Training your mind to focus, quiet the noise, and find clarity.
Mindfulness: Paying full, calm attention to what's happening right now without judging it.
Presence: Being fully locked into the current moment, or carrying a confident, magnetic aura.
Awareness: Being awake, alert, and tuned in to yourself and the world around you.
Sentience: The ability to feel, perceive, and experience life consciously.
Consciousness: Being fully awake, self-aware, and tuned in to reality.
Awakening: Waking up to a clearer, deeper understanding of yourself and life.
Enlightenment: Reaching deep clarity, wisdom, and freedom from confusion.
Illumination: A sudden flash of mental clarity or spiritual insight.
Revelation: A game-changing realization or truth suddenly becoming crystal clear.
Disillusionment: Letting go of false illusions and finally seeing reality for what it actually is.
Vindication: Being proven right after people doubted or criticized you.
Triumphant: Celebrating a hard-earned victory.
Victorious: Coming out on top as the winner.
Conquering: Defeating obstacles, fears, or challenges completely.
Overcoming: Successfully pushing past a tough barrier or struggle.
Surmounting: Climbing right over a major obstacle in your way.
Transcending: Rising completely above old limits, labels, or struggles.
Mastering: Developing total skill, confidence, and command over a craft or yourself.
Sovereign: Having full authority and rule over yourself.
Autonomous: Independent and free to steer your own life.
Self Reliant: Trusting your own abilities and resources to handle whatever comes your way.
Emancipated: Set completely free from restrictions or control.
Unchained: Broken free from anything holding you back.
Unbound: Untied, unrestricted, and free to move.
Free: Able to choose your own path without being controlled.
Wild: Untamed, bold, and true to your natural spirit.
Alive: Fully awake, energized, and actively living every moment.`);
</script>

const WORDS=(()=>{const seen=new Set();return [RAW,...(window.MORE||[])].join("\n").split("\n").map(l=>{const i=l.indexOf(":");return i>0?[l.slice(0,i).trim(),l.slice(i+1).trim()]:null}).filter(w=>{if(!w||seen.has(w[0]))return false;seen.add(w[0]);return true})})();

/* ===== WORKOUTS ===== */
const DAYS=["Sunday","Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"];
const STRETCH=["Stretch","Roll Out"];
const W={
Monday:{t:"Abs & Lower Body A",s:"Quads, Hamstrings, Glutes, Calves, Inner Thighs, & Core",g:[
["Lower Body",[["Leg Extensions","3 x 12"],["Leg Press","3 x 12"],["Bulgarian Split Squats","3 x 10"],["Hamstring Curls","3 x 12"],["Lifted Calf Raises","4 x 12"],["Wide Dumbbell Sumo Squats","3 x 10"]]],
["Core",[["Ab Crunches","6 x 20"],["Plank","1 Minute"],["Russian Twists","4 x 30 Seconds"]]],
["Finish",[["Stretch",""],["Roll Out",""],["Treadmill Inclined Walking","30 Minutes"]]]]},
Tuesday:{t:"Upper Body A",s:"Chest, Back, Shoulders, Biceps, Triceps, & Forearms",g:[
["Strength",[["Chest Press","4 x 12"],["Wide-Grip Lat Pulldown","3 x 12"],["Seated Cable Row","3 x 12"],["Shoulder Press","4 x 10"],["Lateral Raises","3 x 12"],["Machine Bicep Curls","4 x 10"]]],
["Arms & Rear Delts",[["Overhead Tricep Extensions","3 x 12"],["Hammer Curls","4 x 10"],["Dumbbell Bent-Over Reverse Flies","3 x 12"]]],
["Finish",[["Stretch",""],["Roll Out",""],["Treadmill Inclined Walking","45 Minutes"]]]]},
Wednesday:{t:"Cardio + Abs + Lower Body B",s:"Cardio, Glutes, Hamstrings, Quads, Calves, & Core",g:[
["Lower Body",[["Single-Legged Leg Press","3 x 12"],["Hamstring Curls","3 x 12"],["Weighted Lunges","3 x 5 Laps"]]],
["Core",[["Side Plank","30 Seconds"],["Plank","1 Minute"]]],
["Finish",[["Stretch",""],["Roll Out",""],["Treadmill Inclined Walking","30 Minutes"]]]]},
Thursday:{t:"Rest Day"},
Friday:{t:"Cardio + Upper Body B",s:"Cardio, Chest, Back, Shoulders, Biceps, Triceps, & Forearms",g:[
["Strength",[["Chest Press","3 x 10"],["Close Inside-Grip Lat Pulldowns","3 x 12"],["Rope Lat Pulldowns","3 x 12"],["Shoulder Press","3 x 10"]]],
["Back & Arms",[["Bent-Over Dumbbell Rows","3 x 12"],["Dumbbell Bent-Over Reverse Flies","3 x 12"],["Shoulder Shrugs","3 x 15"],["Reverse Dumbbell Curls","4 x 10"],["Kettlebell Wrist Curls","4 x 12"]]],
["Finish",[["Stretch",""],["Foam Roll",""],["Treadmill Inclined Walking","1 Hour"]]]]},
Saturday:{t:"Rest Day"},Sunday:{t:"Rest Day"}};

/* ===== STORAGE ===== */
const store={
 get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}},
 set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
};
const now=new Date(),todayIdx=now.getDay();
const mon=new Date(now);mon.setDate(now.getDate()-((todayIdx+6)%7));
const wk=mon.toISOString().slice(0,10);
let cur=todayIdx;
const key=d=>`wp:${wk}:${d}`;

document.getElementById("date").textContent=now.toLocaleDateString(undefined,{weekday:"long",month:"long",day:"numeric"});

/* Word picker: never repeats until all used */
function pickWord(){
 let used=store.get("wp:used",[]);
 if(used.length>=WORDS.length)used=[];
 const left=WORDS.map((_,i)=>i).filter(i=>!used.includes(i));
 const i=left[Math.floor(Math.random()*left.length)];
 used.push(i);store.set("wp:used",used);
 return WORDS[i];
}

/* ===== RENDER ===== */
const tabs=document.getElementById("tabs"),view=document.getElementById("view");
const order=[1,2,3,4,5,6,0];
function drawTabs(){
 tabs.innerHTML="";
 order.forEach(i=>{
  const b=document.createElement("button");
  b.className="tab"+(i===cur?" on":"")+(i===todayIdx?" today":"");
  b.textContent=DAYS[i].slice(0,3).toUpperCase();
  b.onclick=()=>{cur=i;draw()};
  tabs.appendChild(b);
 });
}
function draw(){
 drawTabs();
 const name=DAYS[cur],d=W[name];
 if(!d.g){
  view.innerHTML=`<div class="card rest"><p class="eyebrow">${name}</p><h2>Rest Day</h2><p class="sub">Recovery is part of the program. Eat well, hydrate, and sleep deeply.</p></div>`;
  return;
 }
 const state=store.get(key(name),{});
 let total=0,html=`<div class="card"><p class="eyebrow">${name}</p><h2>${d.t}</h2><p class="sub">${d.s}</p><div class="bar"><i id="bar"></i></div><div class="count" id="cnt"></div></div>`;
 d.g.forEach((g,gi)=>{
  html+=`<div class="card"><p class="sec">${g[0]}</p>`;
  g[1].forEach((e,ei)=>{
   const id=gi+"-"+ei;total++;
   html+=`<label class="row"><input type="checkbox" data-id="${id}" ${state[id]?"checked":""}><span class="nm">${e[0]}</span><span class="dose">${e[1]}</span></label>`;
  });
  html+=`</div>`;
 });
 view.innerHTML=html;
 const upd=(celebrate)=>{
  const n=view.querySelectorAll("input:checked").length;
  document.getElementById("bar").style.width=(n/total*100)+"%";
  document.getElementById("cnt").textContent=`${n} of ${total} completed`;
  if(celebrate&&n===total)reward(name);
 };
 view.querySelectorAll("input").forEach(c=>c.onchange=()=>{
  const s=store.get(key(name),{});
  s[c.dataset.id]=c.checked;store.set(key(name),s);
  upd(c.checked);
 });
 upd(false);
}
function reward(name){
 let w=store.get(key(name)+":word",null);
 if(!w){w=pickWord();store.set(key(name)+":word",w)}
 document.getElementById("mw").textContent=w[0];
 document.getElementById("md").textContent=w[1];
 document.getElementById("ov").classList.add("show");
}
document.getElementById("mc").onclick=()=>document.getElementById("ov").classList.remove("show");
document.getElementById("reset").onclick=()=>{
 const n=DAYS[cur];
 try{localStorage.removeItem(key(n));localStorage.removeItem(key(n)+":word")}catch(e){}
 draw();
};
draw();
</script>
</body>
</html>

import streamlit as st
import streamlit.components.v1 as components

st.set_page_config(
    page_title="Washing Machine Controller",
    page_icon="🧺",
    layout="wide",
    initial_sidebar_state="collapsed"
)

st.markdown("""
<style>
.stApp {
    background: #0B1522;
}
header, footer, #MainMenu {
    display: none !important;
}
.block-container {
    padding: 0 !important;
    max-width: 100% !important;
}
iframe {
    width: 100% !important;
    height: 100vh !important;
    border: none !important;
}
</style>
""", unsafe_allow_html=True)

html = r"""
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">

<style>
* {
    box-sizing: border-box;
}

:root {
    --bg: #0B1522;
    --panel: #122337;
    --border: #30485D;
    --text: #E0EDF5;
    --muted: #91ACBF;
    --active: #25897E;
    --mint: #8AE1D2;
    --button: #1B344B;
}

body {
    margin: 0;
    background: var(--bg);
    color: var(--text);
    font-family: Arial, sans-serif;
    height: 100vh;
    padding: 0 1.5vw 2vh;
    display: flex;
    flex-direction: column;
    font-size: clamp(13px, 1.05vw, 20px);
}

.top {
    height: 12vh;
    min-height: 65px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.eyebrow {
    color: var(--mint);
    font-family: monospace;
    font-size: .82em;
    font-weight: bold;
    letter-spacing: 1.5px;
    text-transform: uppercase;
}

h1 {
    margin: 5px 0;
    font-size: 1.8em;
    letter-spacing: -.5px;
}

button {
    background: var(--button);
    border: 1px solid #41627C;
    color: var(--text);
    border-radius: 8px;
    padding: .8em 1.1em;
    font-size: .95em;
    font-weight: 600;
    cursor: pointer;
    transition: .2s;
}

button:hover {
    background: #24536A;
    border-color: var(--mint);
}

.actions {
    display: flex;
    gap: 10px;
}

.layout {
    display: grid;
    grid-template-columns: 27fr 43fr 30fr;
    gap: 1vw;
    flex: 1;
    min-height: 0;
}

.panel {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 15px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    min-width: 0;
}

.panel-title {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--border);
    height: 7vh;
    min-height: 40px;
    padding: 0 1.1em;
    font-size: 1.05em;
    font-weight: bold;
    flex-shrink: 0;
}

.badge {
    font-size: .8em;
    color: var(--muted);
    font-weight: normal;
}

.badge::before {
    content: "";
    display: inline-block;
    height: 8px;
    width: 8px;
    background: var(--mint);
    margin-right: 7px;
    border-radius: 50%;
}

.machine-room {
    flex: 1;
    min-height: 0;
    display: flex;
    background:
        linear-gradient(
            180deg,
            #162B40 0%,
            #3B556A 76%,
            #273B4E 76%,
            #101E2B 100%
        );
}

.machine-room svg {
    width: 100%;
    height: 100%;
}

.instruments {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1px;
    background: var(--border);
    border-top: 1px solid var(--border);
}

.instrument {
    background: var(--panel);
    padding: 1.7vh 1em;
}

.instrument span {
    display: block;
    font-size: .82em;
    color: var(--muted);
    margin-bottom: 6px;
}

.instrument strong {
    font-size: 1.1em;
}

#diagram {
    width: 100%;
    flex: 1;
    min-height: 0;
    background-image:
        radial-gradient(#284058 1px, transparent 1px);
    background-size: 18px 18px;
}

.diagram-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 1.2em;
    border-top: 1px solid var(--border);
    height: 6vh;
    min-height: 40px;
    color: var(--muted);
    font-size: .85em;
}

.diagram-footer button {
    padding: .45em 1em;
}

.workspace {
    flex: 1;
    padding: 1.4em;
    display: flex;
    flex-direction: column;
    gap: 2vh;
    min-height: 0;
}

.row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
}

.progress {
    height: 6px;
    background: #30485D;
    border-radius: 10px;
    overflow: hidden;
    flex-shrink: 0;
}

.progress-fill {
    height: 100%;
    background: var(--mint);
    border-radius: 10px;
    transition: width .3s;
}

.question {
    margin: .4em 0;
    font-size: 1.4em;
    line-height: 1.3;
    font-weight: bold;
}

.muted {
    color: var(--muted);
    line-height: 1.5;
}

.options {
    display: grid;
    gap: 1.4vh;
}

.option {
    width: 100%;
    display: flex;
    align-items: center;
    gap: 14px;
    text-align: left;
    padding: 1.5vh 1em;
    font-size: 1em;
}

.letter {
    border: 1px solid #507089;
    border-radius: 5px;
    padding: 5px 9px;
    color: #B7D9EB;
    font-family: monospace;
}

.correct {
    background: #25897E !important;
    border-color: #8AE1D2 !important;
}

.incorrect {
    background: #532F39 !important;
    border-color: #F09595 !important;
}

.feedback {
    min-height: 22px;
    font-size: .92em;
}

.guide {
    margin-top: auto;
    border-top: 1px solid var(--border);
    padding-top: 1em;
}

.guide p {
    margin: .5em 0;
    font-size: .9em;
    line-height: 1.5;
    color: var(--muted);
}

.primary {
    background: #25897E;
    border-color: #65CDBE;
    font-size: 1em;
    padding: 1em;
    width: 100%;
}

.primary:hover {
    background: #2A9F91;
}

.success-icon {
    width: 56px;
    height: 56px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: #205E57;
    color: var(--mint);
    border: 1px solid var(--mint);
    font-size: 28px;
}

dialog {
    width: min(550px, 92vw);
    padding: 24px;
    background: #122337;
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 14px;
}

dialog::backdrop {
    background: rgba(3, 10, 20, .8);
}

#modalContent {
    line-height: 1.7;
    max-height: 60vh;
    overflow-y: auto;
    margin-top: 18px;
}

.log-row {
    border-bottom: 1px solid var(--border);
    padding: 9px 0;
    color: #B8D7E9;
    font-size: .92em;
}

#drum {
    transform-origin: 180px 216px;
}

#dial {
    transform-origin: 177px 76px;
    transition: transform .6s;
}

#water {
    display: none;
    animation: waves 1.8s linear infinite;
}

.WASH #water,
.RINSE #water {
    display: block;
}

.RINSE #water {
    translate: 0 -16px;
    opacity: .8;
}

.WASH #drum,
.RINSE #drum {
    animation: tumble 1.8s ease-in-out infinite alternate;
}

.SPIN #drum {
    animation: spin .3s linear infinite;
    filter: blur(1px);
}

@keyframes tumble {
    to { transform: rotate(540deg); }
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

@keyframes waves {
    to { transform: translateX(-60px); }
}

@media (max-height: 680px) {
    .workspace {
        gap: 1.3vh;
        padding: 1em;
    }

    .question {
        font-size: 1.2em;
    }

    .option {
        padding: 1vh .9em;
    }
}

@media (max-width: 900px) {
    body {
        height: auto;
        padding: 12px;
    }

    .top {
        height: auto;
        flex-wrap: wrap;
        gap: 10px;
        margin-bottom: 15px;
    }

    .layout {
        display: flex;
        flex-direction: column;
        gap: 15px;
    }

    .panel {
        min-height: 480px;
    }

    .machine-room {
        height: 380px;
        flex: auto;
    }

    #diagram {
        height: auto;
        aspect-ratio: 1.14;
        flex: auto;
    }

    .workspace {
        gap: 15px;
    }
}
</style>
</head>

<body>

<div class="top">
    <div>
        <div class="eyebrow">
            Guided Exercise 01 · Normal Operation
        </div>
        <h1>Washing Machine Controller</h1>
    </div>

    <div class="actions">
        <button onclick="showRequirements()">
            Requirements
        </button>
        <button onclick="resetExercise()">
            ↺ Reset
        </button>
    </div>
</div>

<div class="layout">

    <!-- PHYSICAL SYSTEM -->

    <div class="panel">

        <div class="panel-title">
            Physical system
            <span class="badge">Live</span>
        </div>

        <div class="machine-room">

        <svg id="machine"
             viewBox="0 0 360 380"
             xmlns="http://www.w3.org/2000/svg">

            <defs>

                <linearGradient id="blue"
                                x1="0" x2="1"
                                y1="0" y2=".25">

                    <stop offset="0" stop-color="#113758"/>
                    <stop offset=".04" stop-color="#468EDF"/>
                    <stop offset=".15" stop-color="#2775C6"/>
                    <stop offset=".7" stop-color="#195BA8"/>
                    <stop offset=".96" stop-color="#114481"/>
                    <stop offset="1" stop-color="#082D58"/>

                </linearGradient>

                <linearGradient id="steel"
                                x1="0" y1="0"
                                x2=".8" y2="1">

                    <stop offset="0" stop-color="#FFFFFF"/>
                    <stop offset=".29" stop-color="#748695"/>
                    <stop offset=".49" stop-color="#24394C"/>
                    <stop offset=".7" stop-color="#E6F4FF"/>
                    <stop offset="1" stop-color="#657888"/>

                </linearGradient>

                <radialGradient id="glass"
                                cx=".35" cy=".2" r=".8">

                    <stop offset="0"
                          stop-color="#DDFAFF"
                          stop-opacity=".3"/>

                    <stop offset=".65"
                          stop-color="#5791AA"
                          stop-opacity=".04"/>

                    <stop offset="1"
                          stop-color="#021426"
                          stop-opacity=".72"/>

                </radialGradient>

                <clipPath id="window">
                    <circle cx="180" cy="216" r="85"/>
                </clipPath>

                <pattern id="holes"
                         width="10"
                         height="10"
                         patternUnits="userSpaceOnUse">

                    <circle cx="5" cy="5"
                            r="2" fill="#041221"/>

                </pattern>

            </defs>

            <!-- Laboratory wall -->

            <path d="M-200 32H560
                     M-200 157H560
                     M-200 282H560
                     M24 0V287
                     M336 0V287
                     M-150 345H550
                     M50 290L-40 390
                     M310 290L400 390"
                  stroke="#90B5CB"
                  opacity=".23"/>

            <!-- Machine shadow -->

            <ellipse cx="180" cy="351"
                     rx="162" ry="17"
                     fill="#06101B"
                     opacity=".7"/>

            <!-- Machine feet -->

            <path d="M64 340v15h32v-15
                     M264 340v15h32v-15"
                  fill="#050E16"/>

            <!-- Main machine body -->

            <rect x="44" y="35"
                  width="272" height="312"
                  rx="11"
                  fill="url(#blue)"
                  stroke="#648FBC"/>

            <path d="M45 42L57 26H303L315 42Z"
                  fill="#5696D6"/>

            <path d="M47 43H313"
                  stroke="#AAD9FF"
                  stroke-width="2"/>

            <path d="M46 109H314M46 323H314"
                  stroke="#0A335E"
                  stroke-width="2"/>

            <!-- Detergent drawer -->

            <rect x="58" y="57"
                  width="78" height="36"
                  rx="4"
                  fill="#16539A"
                  stroke="#5393D6"/>

            <path d="M74 85H120"
                  stroke="#092E59"
                  stroke-width="5"
                  stroke-linecap="round"/>

            <text x="97" y="73"
                  text-anchor="middle"
                  fill="white"
                  font-size="10"
                  font-weight="bold"
                  letter-spacing="2">
                ZARM
            </text>

            <!-- Programme dial -->

            <circle cx="177" cy="77" r="25"
                    fill="#092546"
                    stroke="#6BABE5"
                    stroke-dasharray="2 5"/>

            <circle cx="177" cy="76" r="20"
                    fill="url(#steel)"/>

            <circle cx="177" cy="76" r="15"
                    fill="#20354B"/>

            <path id="dial"
                  d="M177 62v9"
                  stroke="#91FFED"
                  stroke-width="3"/>

            <!-- Digital screen -->

            <rect x="218" y="56"
                  width="82" height="40"
                  rx="5"
                  fill="#041823"
                  stroke="#5486AF"/>

            <text id="display"
                  x="259" y="78"
                  fill="#8AFFEA"
                  font-family="monospace"
                  font-size="15"
                  text-anchor="middle">
                IDLE
            </text>

            <path d="M234 87h50"
                  stroke="#60C9BC"
                  stroke-dasharray="6 3"/>

            <!-- Metallic door -->

            <circle cx="180" cy="219"
                    r="104" fill="#0B3467"/>

            <circle cx="180" cy="216"
                    r="102" fill="url(#steel)"/>

            <circle cx="180" cy="216"
                    r="94" fill="#081725"
                    stroke="#D3E2EF"/>

            <circle cx="180" cy="216"
                    r="86" fill="#293D4F"
                    stroke="#758997"
                    stroke-width="3"/>

            <g clip-path="url(#window)">

                <!-- Rotating drum -->

                <g id="drum">

                    <circle cx="180"
                            cy="216"
                            r="86"
                            fill="url(#holes)"/>

                    <path fill="#F3A43A"
                          d="M84 232
                             Q126 180 156 217
                             T227 253
                             L171 323H80Z"/>

                    <path fill="#E45D72"
                          d="M123 303
                             Q117 249 158 235
                             T205 209
                             Q244 178 269 218
                             V308Z"/>

                    <path fill="#96E2DC"
                          d="M93 260
                             Q131 228 154 257
                             T201 265
                             Q239 228 274 243
                             L256 315H90Z"/>

                    <path fill="#627CE3"
                          d="M130 308
                             Q174 265 197 280
                             T266 248L259 310Z"/>

                    <path d="M108 236
                             Q132 201 149 228
                             M166 248
                             Q206 235 220 213
                             M144 262
                             Q167 290 191 276"
                          fill="none"
                          stroke="white"
                          opacity=".32"
                          stroke-width="7"
                          stroke-linecap="round"/>

                </g>

                <!-- Animated water -->

                <g id="water">

                    <path d="M60 235
                             q15 -8 30 0
                             t30 0t30 0t30 0
                             t30 0t30 0t30 0
                             t30 0t30 0t30 0
                             v90H60Z"
                          fill="#58D8FF"
                          fill-opacity=".54"
                          stroke="#CEF5FF"
                          stroke-width="3"/>

                    <g fill="#E4FFFF" opacity=".8">

                        <circle cx="150" cy="229" r="5"/>
                        <circle cx="161" cy="222" r="3"/>
                        <circle cx="188" cy="231" r="6"/>
                        <circle cx="235" cy="227" r="4"/>
                        <circle cx="257" cy="232" r="7"/>

                    </g>

                </g>

                <!-- Glass reflection -->

                <circle cx="180" cy="216"
                        r="85" fill="url(#glass)"/>

                <path d="M107 202
                         Q124 127 211 145
                         Q142 156 107 202"
                      fill="white"
                      opacity=".28"/>

            </g>

            <circle cx="280" cy="335"
                    r="8" fill="#113E73"
                    stroke="#447EB5"/>

        </svg>

        </div>

        <div class="instruments">

            <div class="instrument">
                <span>Door interlock</span>
                <strong id="door">Released</strong>
            </div>

            <div class="instrument">
                <span>Drum speed</span>
                <strong id="speed">0 rpm</strong>
            </div>

            <div class="instrument">
                <span>Water level</span>
                <strong id="level">Empty</strong>
            </div>

            <div class="instrument">
                <span>Cycle progress</span>
                <strong id="cycle">0%</strong>
            </div>

        </div>

    </div>

    <!-- STATE DIAGRAM -->

    <div class="panel">

        <div class="panel-title">
            State diagram
            <span class="badge" id="mode">
                Build
            </span>
        </div>

        <svg id="diagram"
             viewBox="0 0 570 500">
        </svg>

        <div class="diagram-footer">
            <span class="badge">Active state</span>
            <button onclick="showLog()">Event log</button>
        </div>

    </div>

    <!-- ENGINEERING WORKSPACE -->

    <div class="panel">

        <div class="panel-title">
            Engineering workspace
        </div>

        <div class="workspace"
             id="workspace"
             aria-live="polite">
        </div>

    </div>

</div>

<!-- Requirements and event log modal -->

<dialog id="modal">

    <div class="row">
        <strong id="modalTitle"></strong>

        <button onclick="
            document.getElementById('modal').close()
        ">
            Close ×
        </button>
    </div>

    <div id="modalContent"></div>

</dialog>

<script>

const $ = id => document.getElementById(id);

const states = [
    "IDLE", "SETUP", "WASH",
    "RINSE", "SPIN", "DONE"
];

const events = [
    "Programme selected",
    "Start pressed",
    "Wash timer finishes",
    "Rinse timer finishes",
    "Spin timer finishes",
    "Load removed"
];

const statusMessages = [
    "Awaiting programme",
    "Preparing programme",
    "Washing in progress",
    "Rinsing in progress",
    "Spinning in progress",
    "Programme complete"
];

const questions = [

    {
        type: "state",
        question: "Which state should follow IDLE?",
        options: ["WASH", "SETUP", "SPIN"],
        answer: "SETUP"
    },

    {
        type: "event",
        question: "Which event initiates preparation?",
        options: [
            "Start pressed",
            "Programme selected",
            "Door opened"
        ],
        answer: "Programme selected"
    },

    {
        type: "state",
        question: "Which state follows preparation?",
        options: ["RINSE", "WASH", "DONE"],
        answer: "WASH"
    },

    {
        type: "event",
        question: "Which event initiates washing?",
        options: [
            "Start pressed",
            "Programme selected",
            "Wash timer finishes"
        ],
        answer: "Start pressed"
    },

    {
        type: "guard",
        question:
            "Which condition must be satisfied before washing begins?",
        options: [
            "Drum spinning",
            "Door secured",
            "Door open"
        ],
        answer: "Door secured"
    },

    {
        type: "state",
        question: "Which state follows washing?",
        options: ["SPIN", "IDLE", "RINSE"],
        answer: "RINSE"
    },

    {
        type: "event",
        question: "Which event ends the washing stage?",
        options: [
            "Wash timer finishes",
            "Start pressed",
            "Spin timer finishes"
        ],
        answer: "Wash timer finishes"
    },

    {
        type: "state",
        question: "Which state follows rinsing?",
        options: ["DONE", "SPIN", "SETUP"],
        answer: "SPIN"
    },

    {
        type: "event",
        question: "Which event initiates spinning?",
        options: [
            "Programme selected",
            "Wash timer finishes",
            "Rinse timer finishes"
        ],
        answer: "Rinse timer finishes"
    },

    {
        type: "state",
        question: "Which state follows spinning?",
        options: ["DONE", "WASH", "IDLE"],
        answer: "DONE"
    },

    {
        type: "event",
        question:
            "Which event indicates programme completion?",
        options: [
            "Start pressed",
            "Spin timer finishes",
            "Rinse timer finishes"
        ],
        answer: "Spin timer finishes"
    },

    {
        type: "state",
        question:
            "Which state should the controller return to after unloading?",
        options: ["SETUP", "RINSE", "IDLE"],
        answer: "IDLE"
    },

    {
        type: "event",
        question:
            "Which event completes the normal operating cycle?",
        options: [
            "Load removed",
            "Start pressed",
            "Wash timer finishes"
        ],
        answer: "Load removed"
    }

];

const requirements = `
The washing machine initially waits for programme selection.
After selecting a programme, the machine prepares for operation.
Pressing the Start button initiates washing only if the door
is secured. After washing is completed, the machine proceeds
to rinsing and then spinning. Once spinning is completed,
the programme finishes. After the laundry is removed,
the controller returns to its initial waiting state.
`;

let questionIndex = 0;
let currentState = "IDLE";
let phase = "Build";
let configuredTransitions = [];
let identifiedStates = new Set(["IDLE"]);
let pendingTransition = {};
let eventLog = [];
let historyLog = [];
let doorSecured = false;
let timer = null;
let locked = false;

// --------------------------------------------------
// REQUIREMENTS AND EVENT LOG
// --------------------------------------------------

function openModal(title, content) {

    $("modalTitle").textContent = title;
    $("modalContent").innerHTML = content;

    if (!$("modal").open) {
        $("modal").showModal();
    }

}

function showRequirements() {

    openModal(
        "System requirements",
        requirements
    );

}

function showLog() {

    let content = eventLog.map(
        (entry, i) => `
            <div class="log-row">
                ${String(i + 1).padStart(2, "0")}
                · ${entry}
            </div>
        `
    ).join("");

    openModal("Controller event log", content);

    $("modalContent").scrollTop =
        $("modalContent").scrollHeight;

}

function addLog(message) {

    eventLog.push(message);

    if (
        $("modal").open &&
        $("modalTitle").textContent ===
        "Controller event log"
    ) {
        showLog();
    }

}

// --------------------------------------------------
// CIRCULAR STATE DIAGRAM
// --------------------------------------------------

function drawDiagram() {

    const positions = [
        [285, 73],
        [439, 162],
        [439, 340],
        [285, 429],
        [131, 340],
        [131, 162]
    ];

    const labels = [
        [411, 63],
        [501, 247],
        [412, 451],
        [158, 451],
        [66, 251],
        [159, 63]
    ];

    let svg = `
        <defs>
            <marker id="arrow"
                    viewBox="0 0 10 10"
                    refX="9" refY="5"
                    markerWidth="6"
                    markerHeight="6"
                    orient="auto">

                <path d="M0 0L10 5L0 10Z"
                      fill="#8AE1D2"/>

            </marker>
        </defs>

        <circle cx="285"
                cy="251"
                r="178"
                fill="none"
                stroke="#30485D"
                stroke-dasharray="3 7"/>

        <circle cx="285"
                cy="7"
                r="5"
                fill="#8AE1D2"/>
    `;

    function line(x1, y1, x2, y2) {

        svg += `
            <line x1="${x1}"
                  y1="${y1}"
                  x2="${x2}"
                  y2="${y2}"
                  stroke="#8AE1D2"
                  stroke-width="2.3"
                  marker-end="url(#arrow)"/>
        `;

    }

    function text(
        x, y, value,
        size = 14,
        color = "#E0EDF5",
        weight = 500
    ) {

        svg += `
            <text x="${x}"
                  y="${y}"
                  text-anchor="middle"
                  dominant-baseline="middle"
                  fill="${color}"
                  font-size="${size}"
                  font-weight="${weight}">
                ${value}
            </text>
        `;

    }

    // Initial-state indicator

    line(285, 12, 285, 30);

    // Draw only configured transitions

    configuredTransitions.forEach((transition, i) => {

        const [x1, y1] = positions[i];

        const [x2, y2] =
            positions[(i + 1) % 6];

        const distance =
            Math.hypot(x2 - x1, y2 - y1);

        const dx = (x2 - x1) / distance;
        const dy = (y2 - y1) / distance;

        line(
            x1 + 41 * dx,
            y1 + 41 * dy,
            x2 - 44 * dx,
            y2 - 44 * dy
        );

        const [lx, ly] = labels[i];

        if (i === 4) {

            text(lx, ly - 9, "Spin timer");
            text(lx, ly + 9, "finishes");

        } else {

            text(lx, ly, transition.event);

        }

        if (transition.guard) {

            text(
                lx, ly + 18,
                "[" + transition.guard + "]",
                14, "#8AE1D2"
            );

        }

    });

    // Draw progressively identified states

    states.forEach((state, i) => {

        if (!identifiedStates.has(state)) {
            return;
        }

        const [x, y] = positions[i];

        const active = state === currentState;

        svg += `
            <circle cx="${x}"
                    cy="${y}"
                    r="38"
                    fill="${active ? "#25897E" : "#1B344B"}"
                    stroke="${active ? "#8AE1D2" : "#608399"}"
                    stroke-width="2"
                    style="${active ?
                    "filter:drop-shadow(0 0 8px #25897E99)" :
                    ""}"/>
        `;

        text(x, y + 1, state, 16, "#FFFFFF", 700);

    });

    // Centre information

    if (phase === "Running" || phase === "Verified") {

        text(
            285, 215,
            "CURRENT STATE",
            13, "#91ACBF", 700
        );

        text(
            285, 253,
            currentState,
            34, "#8AE1D2", 700
        );

        text(
            285, 288,
            statusMessages[states.indexOf(currentState)],
            15
        );

    } else {

        text(
            285, 215,
            "MODEL DEVELOPMENT",
            13, "#91ACBF", 700
        );

        text(
            285, 253,
            configuredTransitions.length + " / 6",
            34, "#8AE1D2", 700
        );

        text(
            285, 288,
            "Transitions configured",
            15
        );

    }

    $("diagram").innerHTML = svg;
    $("mode").textContent = phase;

}

// --------------------------------------------------
// MACHINE STATE-ENTRY ACTIONS
// --------------------------------------------------

function enterState(state) {

    currentState = state;

    const i = states.indexOf(state);

    if (state === "IDLE" || state === "DONE") {
        doorSecured = false;
    }

    $("machine").setAttribute("class", state);
    $("display").textContent = state;

    $("dial").style.transform =
        state === "IDLE" ?
        "rotate(0deg)" :
        "rotate(80deg)";

    $("door").textContent =
        doorSecured ? "Secured" :
        state === "SETUP" ?
        "Preparing" : "Released";

    const speeds = [0, 0, 50, 50, 1000, 0];

    $("speed").textContent = speeds[i] + " rpm";

    $("level").textContent =
        state === "WASH" ? "Wash level" :
        state === "RINSE" ? "Rinse level" :
        "Empty";

    const progress = [0, 10, 21, 47, 68, 100];

    $("cycle").textContent =
        (phase === "Verified" ? 100 : progress[i]) + "%";

    drawDiagram();

}

// --------------------------------------------------
// QUESTION SYSTEM
// --------------------------------------------------

function shuffle(array) {

    const result = [...array];

    for (let i = result.length - 1; i > 0; i--) {

        const j = Math.floor(Math.random() * (i + 1));

        [result[i], result[j]] =
            [result[j], result[i]];

    }

    return result;

}

function progressBar(value) {

    return `
        <div class="progress">
            <div class="progress-fill"
                 style="width:${value}%">
            </div>
        </div>
    `;

}

function showQuestion() {

    if (questionIndex >= questions.length) {

        phase = "Ready";
        drawDiagram();
        showReady();

        return;

    }

    const q = questions[questionIndex];

    const current =
        states[configuredTransitions.length];

    const typeLabels = {
        state: "Next state",
        event: "Event",
        guard: "Guard condition"
    };

    const guides = {

        state:
            "A state describes what the system is doing. " +
            "Use Requirements to identify the next stage.",

        event:
            "An event triggers a transition between states.",

        guard:
            "A guard is a condition that must be true " +
            "when the event occurs. Guards are written " +
            "inside square brackets."

    };

    $("workspace").innerHTML = `

        <div class="row">
            <div class="eyebrow">
                Decision ${questionIndex + 1} / 13
            </div>

            <span class="muted">
                ${questionIndex} complete
            </span>
        </div>

        ${progressBar(questionIndex / 13 * 100)}

        <div>

            <div class="eyebrow">
                From ${current} · ${typeLabels[q.type]}
            </div>

            <div class="question">
                ${q.question}
            </div>

        </div>

        <div class="options" id="options"></div>

        <div class="feedback" id="feedback"></div>

        <div class="guide">

            <div class="eyebrow">
                Modelling guide
            </div>

            <p>${guides[q.type]}</p>

        </div>

    `;

    shuffle(q.options).forEach((option, i) => {

        const button = document.createElement("button");

        button.className = "option";

        button.innerHTML = `
            <span class="letter">${"ABC"[i]}</span>
            <span>${option}</span>
        `;

        button.onclick = event => {

            if (locked || event.detail > 1) {
                return;
            }

            checkAnswer(option, button);

        };

        $("options").appendChild(button);

    });

}

function checkAnswer(answer, button) {

    const q = questions[questionIndex];

    if (answer !== q.answer) {

        button.classList.add("incorrect");

        $("feedback").innerHTML = `
            <span style="color:#FFB0A8">
                Try again. Review the system requirements.
            </span>
        `;

        return;

    }

    locked = true;

    button.classList.add("correct");

    $("feedback").innerHTML = `
        <span style="color:#8AE1D2">
            ✓ Correct
        </span>
    `;

    if (q.type === "state") {

        pendingTransition = {

            from: states[configuredTransitions.length],
            to: answer,
            event: null,
            guard: null

        };

        identifiedStates.add(answer);

        addLog("State identified · " + answer);

    }

    if (q.type === "event") {

        pendingTransition.event = answer;

        addLog("Event configured · " + answer);

        // SETUP requires a separate guard decision.

        if (pendingTransition.from !== "SETUP") {

            configuredTransitions.push({
                ...pendingTransition
            });

            pendingTransition = {};

        }

    }

    if (q.type === "guard") {

        pendingTransition.guard = answer;

        addLog("Guard configured · [" + answer + "]");

        configuredTransitions.push({
            ...pendingTransition
        });

        pendingTransition = {};

    }

    questionIndex++;

    drawDiagram();

    timer = setTimeout(() => {

        locked = false;
        showQuestion();

    }, 550);

}

// --------------------------------------------------
// MODEL CONSTRUCTION COMPLETE
// --------------------------------------------------

function showReady() {

    $("workspace").innerHTML = `

        <div class="eyebrow">
            13 / 13 decisions
        </div>

        ${progressBar(100)}

        <div class="success-icon">✓</div>

        <div class="eyebrow">
            Model construction complete
        </div>

        <div class="question">
            Controller ready for verification.
        </div>

        <div class="muted">
            Run the accelerated cycle to verify all
            six transitions and the door guard.
        </div>

        <button class="primary"
                onclick="runVerification()">
            ▶ Run Verification Cycle
        </button>

        <div class="guide">

            <div class="eyebrow">
                Normal operation
            </div>

            <p>
                6 transitions · 19 seconds ·
                Simulated readings
            </p>

        </div>

    `;

}

// --------------------------------------------------
// FINITE-STATE-MACHINE CONTROLLER
// --------------------------------------------------

const generatedInputs = {

    IDLE: {
        duration: 2000,
        event: "Programme selected"
    },

    SETUP: {
        duration: 2000,
        event: "Start pressed"
    },

    WASH: {
        duration: 5000,
        event: "Wash timer finishes"
    },

    RINSE: {
        duration: 4000,
        event: "Rinse timer finishes"
    },

    SPIN: {
        duration: 4000,
        event: "Spin timer finishes"
    },

    DONE: {
        duration: 2000,
        event: "Load removed"
    }

};

function evaluateGuard(guard) {

    if (!guard) {
        return true;
    }

    if (guard === "Door secured") {
        return doorSecured === true;
    }

    return false;

}

function dispatchEvent(event) {

    if (phase !== "Running") {
        return false;
    }

    const transition = configuredTransitions.find(
        item =>
            item.from === currentState &&
            item.event === event
    );

    if (!transition) {
        return false;
    }

    if (!evaluateGuard(transition.guard)) {
        return false;
    }

    historyLog.push({

        from: transition.from,
        to: transition.to,
        event: transition.event,
        guard: transition.guard,
        secured: doorSecured

    });

    addLog(
        transition.from +
        " → " +
        transition.to +
        " · " +
        event +
        (transition.guard ?
            " [" + transition.guard + "] ✓" : "")
    );

    enterState(transition.to);

    if (currentState === "IDLE") {

        verifySequence();

    } else {

        scheduleEvent();

    }

    return true;

}

function scheduleEvent() {

    const input = generatedInputs[currentState];

    const lastTransition =
        historyLog[historyLog.length - 1];

    $("workspace").innerHTML = `

        <div class="eyebrow">
            Verification cycle · ${historyLog.length} / 6
        </div>

        ${progressBar(historyLog.length / 6 * 100)}

        <div>

            <div class="eyebrow">
                Controller status
            </div>

            <div class="question">
                ${statusMessages[states.indexOf(currentState)]}
            </div>

        </div>

        <div>

            <div class="eyebrow">
                Last event
            </div>

            <p class="muted">
                ${lastTransition ?
                    lastTransition.event :
                    "Cycle initialised"}
            </p>

        </div>

        <div>

            <div class="eyebrow">
                Next event
            </div>

            <div class="question">
                ${input.event}
            </div>

            <div class="muted">
                After ${input.duration / 1000} seconds
            </div>

            ${currentState === "SETUP" ?
                '<p style="color:#8AE1D2">[Door secured]</p>' :
                ""}

        </div>

        <div class="guide">

            <div class="eyebrow">
                Automatic demonstration
            </div>

            <p>
                Accelerated timings · Simulated readings
            </p>

        </div>

    `;

    timer = setTimeout(() => {

        // Normal-operation door interlock sensor

        if (currentState === "SETUP") {

            doorSecured = true;

            addLog("Door interlock secured");

        }

        // Events are processed through the FSM.

        dispatchEvent(input.event);

    }, input.duration);

}

function runVerification() {

    if (
        phase !== "Ready" &&
        phase !== "Verified"
    ) {
        return;
    }

    clearTimeout(timer);

    historyLog = [];
    doorSecured = false;
    phase = "Running";

    addLog("Verification started");

    enterState("IDLE");

    scheduleEvent();

}

// --------------------------------------------------
// AUTOMATIC SEQUENCE VERIFICATION
// --------------------------------------------------

function verifySequence() {

    clearTimeout(timer);

    const passed =
        historyLog.length === 6 &&
        currentState === "IDLE" &&
        historyLog.every((transition, i) => {

            const correctSource =
                transition.from === states[i];

            const correctTarget =
                transition.to === states[(i + 1) % 6];

            const correctEvent =
                transition.event === events[i];

            const correctGuard =
                i === 1 ?
                transition.guard === "Door secured" &&
                transition.secured === true :
                !transition.guard;

            return (
                correctSource &&
                correctTarget &&
                correctEvent &&
                correctGuard
            );

        });

    if (passed) {

        phase = "Verified";

        addLog(
            "Verification successful · " +
            "All six transitions executed correctly."
        );

        enterState("IDLE");

        showSuccess();

    } else {

        addLog("Verification sequence mismatch");

        $("workspace").innerHTML = `
            <div class="question">
                Verification sequence mismatch.
            </div>

            <button onclick="resetExercise()">
                Reset Exercise
            </button>
        `;

    }

}

// --------------------------------------------------
// SUCCESS SCREEN
// --------------------------------------------------

function showSuccess() {

    $("workspace").innerHTML = `

        <div class="eyebrow">
            Verification complete · 6 / 6
        </div>

        ${progressBar(100)}

        <div class="success-icon">✓</div>

        <div class="eyebrow">
            Verification successful
        </div>

        <div class="question">
            Normal operating cycle successfully verified.
        </div>

        <div class="muted">
            All six transitions executed correctly.
        </div>

        <button class="primary"
                onclick="runVerification()">
            Run Again
        </button>

        <button onclick="resetExercise()">
            Reset Exercise
        </button>

        <div class="guide">

            <div class="eyebrow">
                Final controller state
            </div>

            <p>
                IDLE · Door released · Drum stationary
            </p>

        </div>

    `;

}

// --------------------------------------------------
// COMPLETE RESET
// --------------------------------------------------

function resetExercise() {

    clearTimeout(timer);

    timer = null;

    questionIndex = 0;

    currentState = "IDLE";

    phase = "Build";

    configuredTransitions = [];

    identifiedStates = new Set(["IDLE"]);

    pendingTransition = {};

    historyLog = [];

    eventLog = [
        "Initial state · IDLE"
    ];

    doorSecured = false;

    locked = false;

    if ($("modal").open) {
        $("modal").close();
    }

    enterState("IDLE");

    showQuestion();

}

// Initialise application

resetExercise();

</script>

</body>
</html>
"""

components.html(
    html,
    height=850,
    scrolling=True
)

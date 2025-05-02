Welcome to the autonomous-solar-boat wiki!

<h2 data-start="234" data-end="273" class="">🛥️ IndiBoat – ESP32 Autonomous Boat</h2>
<p data-start="275" data-end="535" class="">This project powers an autonomous solar- and wind-powered boat using an ESP32 microcontroller. The system uses GPS and IMU for navigation, includes PID-controlled autopilot, RC manual override, Rockblock satellite telemetry, and battery-aware motor management.</p>
<hr data-start="537" data-end="540" class="">
<h3 data-start="542" data-end="557" class="">🔧 Features</h3>
<ul data-start="559" data-end="810">
<li data-start="559" data-end="611" class="">
<p data-start="561" data-end="611" class="">Path-following autopilot with PID rudder control</p>
</li>
<li data-start="612" data-end="672" class="">
<p data-start="614" data-end="672" class="">Rockblock 9603 telemetry with retry and watchdog timeout</p>
</li>
<li data-start="673" data-end="697" class="">
<p data-start="675" data-end="697" class="">GPS + IMU navigation</p>
</li>
<li data-start="698" data-end="742" class="">
<p data-start="700" data-end="742" class="">RC manual override (throttle and rudder)</p>
</li>
<li data-start="743" data-end="810" class="">
<p data-start="745" data-end="810" class="">Battery-aware motor throttling and auto-shutdown at low voltage</p>
</li>
</ul>
<hr data-start="812" data-end="815" class="">
<h2 data-start="817" data-end="840" class="">📁 Project Structure</h2>
<pre class="overflow-visible!" data-start="842" data-end="1489"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>IndiBoat/
├── include/
│   ├── Config.h              </span><span><span class="hljs-comment"># Pin mappings and constants</span></span><span>
│   ├── Autopilot.h           </span><span><span class="hljs-comment"># Waypoint navigation</span></span><span>
│   ├── MotorControl.h        </span><span><span class="hljs-comment"># Motor PWM control</span></span><span>
│   ├── RudderControl.h       </span><span><span class="hljs-comment"># Rudder PWM control</span></span><span>
│   ├── GPSModule.h           </span><span><span class="hljs-comment"># GPS reader</span></span><span>
│   ├── IMUModule.h           </span><span><span class="hljs-comment"># IMU reader</span></span><span>
│   ├── BatteryMonitor.h      </span><span><span class="hljs-comment"># INA260 battery data</span></span><span>
│   ├── RCOverride.h          </span><span><span class="hljs-comment"># RC input reading</span></span><span>
│   └── Telemetry.h           </span><span><span class="hljs-comment"># Rockblock message building</span></span><span>
├── src/
│   └── (matching .cpp files </span><span><span class="hljs-keyword">for</span></span><span> each module)
├── platformio.ini            </span><span><span class="hljs-comment"># PlatformIO project file</span></span><span>
└── README.md                 </span><span><span class="hljs-comment"># You're here</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1491" data-end="1494" class="">
<h2 data-start="1496" data-end="1523" class="">⚙️ ESP32 Pin Assignments</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Function | ESP32 GPIO Pin
-- | --
Motor PWM output | 25
Rudder servo output | 26
GPS RX | 16
GPS TX | 17
Rockblock RX | 4
Rockblock TX | 5
Rockblock Sleep | 5
IMU/I2C SDA | 21
IMU/I2C SCL | 22
RC throttle input | 32
RC rudder input | 33

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<p data-start="3215" data-end="3279" class="">This logic is in <code data-start="3232" data-end="3254">src/MotorControl.cpp</code> in <code data-start="3258" data-end="3278">updateMotorPower()</code>.</p>
<hr data-start="3281" data-end="3284" class="">
<h2 data-start="3286" data-end="3311" class="">🛰 Rockblock Telemetry</h2>
<p data-start="3313" data-end="3389" class="">Telemetry messages are compressed strings sent via Iridium every 60 seconds:</p>
<pre class="overflow-visible!" data-start="3391" data-end="3472"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">php-template</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">T:<span class="hljs-tag">&lt;<span class="hljs-name">ms</span></span></span></span><span>&gt; L:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">lat</span></span></span><span>&gt; G:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">lon</span></span></span><span>&gt; H:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">head</span></span></span><span>&gt; S:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">spd</span></span></span><span>&gt; V:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">volt</span></span></span><span>&gt; C:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">curr</span></span></span><span>&gt; W:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">wp</span></span></span><span>&gt; S:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">stat</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<blockquote data-start="3474" data-end="3559">
<p data-start="3476" data-end="3559" class="">Messages are retried until successful. A 10-second watchdog timeout prevents hangs.</p>
</blockquote>
<hr data-start="3561" data-end="3564" class="">
<h2 data-start="3566" data-end="3590" class="">🎮 RC Manual Override</h2>
<p data-start="3592" data-end="3618" class="">When RC signals are valid:</p>
<ul data-start="3619" data-end="3723">
<li data-start="3619" data-end="3668" class="">
<p data-start="3621" data-end="3668" class="">Throttle channel (GPIO 32) controls motor (0–1)</p>
</li>
<li data-start="3669" data-end="3723" class="">
<p data-start="3671" data-end="3723" class="">Rudder channel (GPIO 33) controls steering (-1 to 1)</p>
</li>
</ul>
<p data-start="3725" data-end="3788" class="">Override is detected when valid PWM is received (1000–2000 µs).</p>
<hr data-start="3790" data-end="3793" class="">
<h2 data-start="3795" data-end="3818" class="">🛠 Development Notes</h2>
<ul data-start="3820" data-end="4157">
<li data-start="3820" data-end="3856" class="">
<p data-start="3822" data-end="3856" class="">PlatformIO + VS Code recommended</p>
</li>
<li data-start="3857" data-end="4077" class="">
<p data-start="3859" data-end="3894" class="">Add <code data-start="3863" data-end="3873">lib_deps</code> in <code data-start="3877" data-end="3893">platformio.ini</code>:</p>
<pre class="overflow-visible!" data-start="3897" data-end="4077"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">ini</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-attr">lib_deps</span></span><span> =
  mikalhart/IridiumSBD
  mikalhart/TinyGPSPlus
  pololu/LSM6 Arduino Library
  pololu/LIS3MDL Arduino Library
  adafruit/Adafruit INA260 Library
</span></span></code></div></div></pre>
</li>
<li data-start="4078" data-end="4157" class="">
<p data-start="4080" data-end="4157" class="">Rebuild IntelliSense with <code data-start="4106" data-end="4146">PlatformIO: Rebuild IntelliSense Index</code> if needed.</p>
</li>
</ul>


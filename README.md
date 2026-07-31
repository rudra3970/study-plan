UI Architecture & Styling (HTML & Custom CSS)
Tailwind CSS & Theme Support: * Integrated via CDN with custom color configurations (brand-50 to brand-900).

Supports real-time theme toggling (Dark/Light mode) by manipulating CSS variables and class states.

Glassmorphism Design System: * Uses advanced CSS properties like backdrop-filter: blur(16px) combined with translucent background layers (rgba(...)) to create a sleek, modern frosted glass UI.

GPU-Accelerated Animations:

@keyframes subtleGlow: Creates an animated ambient glow around the main form.

@keyframes fadeInUp: Adds a smooth staggered animation as schedule cards render on the screen.

Custom Scrollbars: Styled with modern CSS pseudo-elements (::-webkit-scrollbar) matching the UI theme.

2. Interactive DOM Components
Header Control Panel: * Holds the branding logo, title, theme toggle button, and a Reset Storage button.

Configuration Form (Inputs):

Exam Date: Validates that the targeted exam date is set in the future.

Daily Study Hours: Restricts input range between 1 to 16 hours.

Syllabus Textarea: Accepts syllabus topics. Adding [Weak] next to a topic flags it for priority handling.

Output Matrix Panel:

Metrics Bar: Displays total preparation duration, study days vs. revision days split, and hours per day.

Filter Bar: Allows real-time filtering between All Days, Weak Areas, and Revision Days.

Dynamic Timeline: Houses generated interactive cards for each day.

3. JavaScript Engine (StudyPlannerApp Class)
The application logic is structured cleanly using JavaScript ES6 Classes:

Core Functionalities:
A. State Management & LocalStorage Sync
Automatically saves your selected theme and active schedule inside the browser's localStorage.

Restores state automatically on page reload so data isn't lost.

B. Algorithmic Schedule Generation (generateAlgorithmSchedule)
Priority Handling: Scans user inputs for [Weak] tags and rearranges syllabus topics to ensure weak concepts get studied first.

80/20 Time Split: Dynamically divides available preparation time into:

80% Active Learning Days: Split into 3 sub-tasks: Active Recall (15 min), Deep Focus Study, and Practical Application.

20% Revision Days: Dedicated to full-length timed mock exams and mistake auditing.

C. Native HTML5 Drag & Drop Engine
Employs real-time spatial calculations (getDragAfterElement) using getBoundingClientRect().

Enables smooth drag-and-drop reordering of schedule cards.

D. Event Delegation & Dynamic Filtering
Efficiently manages DOM filter updates without unnecessary full-page reloads.

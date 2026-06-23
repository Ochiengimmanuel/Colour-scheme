/* ==========================
   COLOR SYSTEM
   ========================== */

:root {
    /* Main Colors */
    --color-primary: #2563eb;      /* Blue */
    --color-secondary: #f59e0b;    /* Amber */
    --color-background: #f8fafc;   /* Light Gray */
    --color-text: #1e293b;         /* Dark Slate */
    --color-muted: #64748b;        /* Gray */

    /* Variations */
    --color-primary-light: #60a5fa;
    --color-primary-dark: #1d4ed8;
}

/* ==========================
   GLOBAL STYLES
   ========================== */

body {
    font-family: Arial, sans-serif;
    background-color: var(--color-background);
    color: var(--color-text);
    margin: 0;
    padding: 20px;
    line-height: 1.6;
}

/* ==========================
   HEADINGS
   ========================== */

h1, h2, h3, h4, h5, h6 {
    color: var(--color-primary);
    margin-bottom: 10px;
}

/* ==========================
   PARAGRAPHS
   ========================== */

p {
    color: var(--color-text);
}

/* ==========================
   LINKS
   ========================== */

a {
    color: var(--color-primary);
    text-decoration: none;
    transition: color 0.3s ease;
}

a:hover {
    color: var(--color-primary-dark);
    text-decoration: underline;
}

/* ==========================
   BUTTONS
   ========================== */

button {
    background-color: var(--color-primary);
    color: white;
    border: none;
    padding: 12px 24px;
    border-radius: 6px;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

button:hover {
    background-color: var(--color-primary-dark);
}

/* Secondary Button */

.btn-secondary {
    background-color: var(--color-secondary);
}

.btn-secondary:hover {
    opacity: 0.9;
}

/* ==========================
   BACKGROUNDS
   ========================== */

.card {
    background-color: white;
    padding: 20px;
    border-radius: 10px;
    margin: 20px 0;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.muted-text {
    color: var(--color-muted);
}

.section-highlight {
    background-color: var(--color-primary-light);
    color: white;
    padding: 20px;
    border-radius: 10px;
}

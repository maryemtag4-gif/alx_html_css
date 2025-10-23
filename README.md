# alx_html_css/* --- 0. General Reset and Setup --- */
/* Reset default browser margins and paddings */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box; /* Use border-box for easier layout management */
}

/* Base body styles */
body {
    font-family: 'Source Sans Pro', sans-serif; /* Primary font from Figma */
    color: #ffffff; /* Default text color for the header/banner area */
}

/* Container for centering content and setting max width */
.container {
    width: 90%; /* Adjust based on Figma's max width */
    max-width: 1000px; /* Example max width, check Figma for actual value */
    margin: 0 auto;
}

/* --- 1. Header and Banner Section (.header) --- */

.header {
    /* Background Image and Overlay */
    background-image: url('images/[BACKGROUND_IMAGE_URL]'); /* Replace with actual path */
    background-size: cover;
    background-position: center;
    /* You likely need an overlay effect (e.g., a dark filter) */
    position: relative;
    /* Set height based on Figma (e.g., a minimum viewport height or fixed height) */
    min-height: 800px; /* Adjust height based on Figma */
    padding-top: 50px; /* Padding for the top content */
}

/* --- 2. Navigation Bar (.navbar) --- */

.navbar {
    display: flex;
    justify-content: space-between; /* Logo on left, links on right */
    align-items: center;
    /* Check Figma for a specific height or padding */
    padding: 10px 0; 
}

.logo img {
    /* Set the logo dimensions from Figma */
    width: [LOGO_WIDTH]px;
    height: auto;
}

.nav-links {
    list-style: none; /* Remove bullet points */
    display: flex;
}

.nav-links li {
    margin-left: 30px; /* Space between links */
}

.nav-links a {
    text-decoration: none;
    color: #ffffff;
    font-size: [NAV_FONT_SIZE]px; /* Set font size from Figma */
    font-weight: bold; /* Check font weight */
    text-transform: uppercase;
}

.nav-links a:hover {
    opacity: 0.8; /* Subtle hover effect */
}

/* --- 3. Hero Content (.hero-content) --- */

.hero-content {
    /* Center the hero content horizontally and vertically within the remaining header space */
    text-align: center;
    padding-top: 150px; /* Adjust vertical spacing */
}

.hero-content h1 {
    font-family: 'Spin-Cycle-OT', cursive; /* Use the secondary, display font */
    font-size: [H1_FONT_SIZE]px; /* Check Figma for the large H1 size */
    font-weight: 700;
    margin-bottom: 20px;
    text-transform: uppercase;
}

.hero-content p {
    font-size: [P_FONT_SIZE]px; /* Size for the "SMILE | LAUGH | GRIN" text */
    font-weight: 300;
    margin-bottom: 40px;
}

/* --- 4. Button Styling (.btn) --- */

.btn {
    display: inline-block;
    padding: 15px 30px;
    border-radius: 22px; /* Check Figma for border radius */
    text-decoration: none;
    cursor: pointer;
    text-transform: uppercase;
    font-weight: 600;
    transition: background-color 0.3s;
}

.btn-primary {
    background-color: [#COLOR_VALUE_PINK]; /* The primary button color from Figma */
    color: #ffffff;
    border: none;
}

.btn-primary:hover {
    opacity: 0.9;
}

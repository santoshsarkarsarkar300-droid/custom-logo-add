# custom-logo-add
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Custom Gem with Company Logo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Custom font */
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Simple scrollbar styling */
        .chat-messages::-webkit-scrollbar {
            width: 6px;
        }
        .chat-messages::-webkit-scrollbar-track {
            background: transparent;
        }
        .chat-messages::-webkit-scrollbar-thumb {
            background-color: rgba(156, 163, 175, 0.5);
            border-radius: 20px;
            border: transparent;
        }
        /* Theming classes */
        .theme-light {
            --bg-primary: #f9fafb; /* gray-50 */
            --bg-secondary: #ffffff; /* white */
            --text-primary: #111827; /* gray-900 */
            --text-secondary: #6b7280; /* gray-500 */
            --border-color: #e5e7eb; /* gray-200 */
            --accent-color: #4f46e5; /* indigo-600 */
        }
        .theme-dark {
            --bg-primary: #111827; /* gray-900 */
            --bg-secondary: #1f2937; /* gray-800 */
            --text-primary: #f9fafb; /* gray-50 */
            --text-secondary: #9ca3af; /* gray-400 */
            --border-color: #374151; /* gray-700 */
            --accent-color: #6366f1; /* indigo-500 */
        }
        /* Apply theme variables */
        .themed {
            background-color: var(--bg-primary);
            color: var(--text-primary);
        }
    </style>
</head>
<body id="body-element" class="theme-light themed transition-colors duration-300 flex items-center justify-center min-h-screen">

    <!-- Main Chat Container -->
    <div class="w-full max-w-2xl mx-4 h-[90vh] max-h-[700px] flex flex-col bg-[var(--bg-secondary)] rounded-2xl shadow-2xl border border-[var(--border-color)]">

        <!-- Header with Logo -->
        <header class="flex items-center justify-between p-4 border-b border-[var(--border-color)] flex-shrink-0">
            <div class="flex items-center space-x-3">
                <!-- 
                    LOGO PLACEMENT: Top-Left Corner 
                    The 'img' tag below is where your logo is placed.
                    The JavaScript will change the 'src' attribute based on the theme.
                -->
                <img id="company-logo" 
                     src="https://i.imgur.com/72pASIV.png" 
                     alt="Company Logo" 
                     class="h-8 w-8 object-contain"
                     onerror="this.onerror=null;this.src='https://placehold.co/32x32/cccccc/000000?text=Logo';">
                <h1 class="text-lg font-bold text-[var(--text-primary)]">My Custom Gem</h1>
            </div>
            
            <!-- Theme Toggle Button -->
            <button id="theme-toggle" class="p-2 rounded-full text-[var(--text-secondary)] hover:bg-[var(--bg-primary)] focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-[var(--accent-color)] focus:ring-offset-[var(--bg-secondary)]">
                <svg id="theme-icon-dark" class="h-5 w-5 hidden" fill="currentColor" viewBox="0 0 20 20"><path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z"></path></svg>
                <svg id="theme-icon-light" class="h-5 w-5" fill="currentColor" viewBox="0 0 20 20"><path d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm-.707 10.607a1 1 0 011.414 0l.707-.707a1 1 0 111.414 1.414l-.707.707a1 1 0 01-1.414 0zM3 11a1 1 0 100-2H2a1 1 0 100 2h1z" fill-rule="evenodd" clip-rule="evenodd"></path></svg>
            </button>
        </header>

        <!-- Chat Messages Area -->
        <main class="flex-1 p-4 overflow-y-auto chat-messages">
            <div class="space-y-4">
                <!-- Message from AI -->
                <div class="flex items-start space-x-3">
                    <div class="p-3 rounded-lg bg-[var(--bg-primary)]">
                        <p class="text-sm text-[var(--text-primary)]">Hello! How can I help you today?</p>
                    </div>
                </div>
                <!-- Message from User -->
                <div class="flex items-start justify-end space-x-3">
                    <div class="p-3 rounded-lg bg-[var(--accent-color)]">
                        <p class="text-sm text-white">Tell me a fun fact about space.</p>
                    </div>
                </div>
                 <!-- Message from AI -->
                <div class="flex items-start space-x-3">
                    <div class="p-3 rounded-lg bg-[var(--bg-primary)]">
                        <p class="text-sm text-[var(--text-primary)]">Of course! A single day on Venus is longer than a whole year on Venus. It rotates incredibly slowly.</p>
                        <p class="text-xs text-[var(--text-secondary)] mt-2">Logo variant used: <span id="logo-variant-note">Light Background Logo</span></p>
                    </div>
                </div>
            </div>
        </main>

        <!-- Input Area -->
        <footer class="p-4 border-t border-[var(--border-color)] flex-shrink-0">
            <div class="flex items-center space-x-2">
                <input type="text" placeholder="Type your message..." class="w-full p-2 bg-[var(--bg-primary)] border border-[var(--border-color)] rounded-lg focus:outline-none focus:ring-2 focus:ring-[var(--accent-color)]">
                <button class="p-2 text-white bg-[var(--accent-color)] rounded-lg hover:opacity-90 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-[var(--accent-color)] focus:ring-offset-[var(--bg-secondary)]">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-8.707l-3-3a1 1 0 00-1.414 1.414L10.586 9H7a1 1 0 100 2h3.586l-1.293 1.293a1 1 0 101.414 1.414l3-3a1 1 0 000-1.414z" clip-rule="evenodd"></path></svg>
                </button>
            </div>
        </footer>
    </div>

    <script>
        // --- SCRIPT FOR THEME AND LOGO SWITCHING ---

        // 1. DEFINE YOUR LOGO ASSETS
        // =================================================================
        // IMPORTANT: The Google Drive links below WILL NOT WORK for a public
        // website because they are not direct links to the image file.
        // You must upload your logos to a service that provides a direct,
        // public URL (e.g., Imgur, Cloudinary, or GitHub Pages).
        // Replace the placeholder URLs with your real, direct URLs.
        // =================================================================
        const logoForLightBg = 'https://drive.google.com/file/d/11tF6QPRTQfIA7QxgG1G58Cs_Tw-qqesV'; 
        const logoForDarkBg = 'https://drive.google.com/file/d/1z3BmH5ypLqs04i5AjxsmHS6d2N0mjWcZ';

        // 2. GET REFERENCES TO THE HTML ELEMENTS
        const themeToggleBtn = document.getElementById('theme-toggle');
        const body = document.getElementById('body-element');
        const companyLogo = document.getElementById('company-logo');
        const logoVariantNote = document.getElementById('logo-variant-note');
        
        const iconDark = document.getElementById('theme-icon-dark');
        const iconLight = document.getElementById('theme-icon-light');

        // 3. ADD EVENT LISTENER FOR THE TOGGLE BUTTON
        themeToggleBtn.addEventListener('click', () => {
            // Toggle the 'theme-dark' class on the body
            body.classList.toggle('theme-dark');
            body.classList.toggle('theme-light');

            // 4. CHECK THE CURRENT THEME AND UPDATE THE LOGO
            if (body.classList.contains('theme-dark')) {
                // It's now Dark Mode
                companyLogo.src = logoForDarkBg;
                logoVariantNote.textContent = 'Dark Background Logo';
                iconDark.classList.remove('hidden');
                iconLight.classList.add('hidden');
            } else {
                // It's now Light Mode
                companyLogo.src = logoForLightBg;
                logoVariantNote.textContent = 'Light Background Logo';
                iconDark.classList.add('hidden');
                iconLight.classList.remove('hidden');
            }
        });

        // Initial check in case user has a system preference for dark mode
        // This is a simplified version. A full implementation would use `matchMedia`.
        // For now, we default to light.
        if (body.classList.contains('theme-dark')) {
            iconDark.classList.remove('hidden');
            iconLight.classList.add('hidden');
        }

    </script>
</body>
</html>

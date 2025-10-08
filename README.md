# nutrimate-final
NutriMate is an AI nutrition planner using Firebase &amp; the Gemini API. It calculates TDEE, generates personalized, calorie-counted meal plans, and provides instant food nutritional facts. 


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NutriMate – Personalized Nutrition Tracker</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, collection, query, where, getDocs, orderBy, limit, addDoc, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        
        // Expose Firebase objects to the global scope for use in the script block
        window.firebaseApp = initializeApp;
        window.getAuth = getAuth;
        window.signInAnonymously = signInAnonymously;
        window.signInWithCustomToken = signInWithCustomToken;
        window.onAuthStateChanged = onAuthStateChanged;
        window.getFirestore = getFirestore;
        window.setDoc = setDoc;
        window.collection = collection;
        window.addDoc = addDoc;
        window.serverTimestamp = serverTimestamp;
        window.doc = doc;
        window.getDocs = getDocs;
        window.query = query;
        window.where = where;
        window.orderBy = orderBy;
        window.limit = limit;
    </script>
    <style>
        /* Custom styles for aesthetic enhancements and animation */
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #d4fc79 0%, #96e6a1 100%);
            min-height: 100vh;
        }
        .container {
            max-width: 90%;
            min-width: 320px;
        }
        /* Custom scrollbar for results */
        #results-container::-webkit-scrollbar, #history-container::-webkit-scrollbar {
            width: 8px;
        }
        #results-container::-webkit-scrollbar-thumb, #history-container::-webkit-scrollbar-thumb {
            background-color: #047857;
            border-radius: 10px;
            border: 2px solid #f3f4f6;
        }
        /* Fade in animation for the choice screen */
        .choice-screen-enter {
            opacity: 0;
            transform: translateY(20px);
        }
        .choice-screen-enter-active {
            opacity: 1;
            transform: translateY(0);
            transition: opacity 500ms ease-out, transform 500ms ease-out;
        }
        /* Custom button background for choice screen */
        .choice-button {
            transition: all 0.3s ease;
            transform: scale(1);
        }
        .choice-button:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
    </style>
</head>
<body class="flex items-center justify-center p-4">

    <div class="container bg-white p-6 md:p-10 rounded-xl shadow-2xl space-y-6 flex flex-col lg:flex-row lg:space-y-0 lg:space-x-8">

        <!-- Main Display Area -->
        <div id="main-content" class="w-full lg:w-1/2 p-4 lg:p-0">
            <!-- Content will be injected here (Auth, Choice, Planner, Search) -->
        </div>
        
        <!-- History/Results Display Section (Side panel on large screens) -->
        <div class="lg:w-1/2 p-4 bg-gray-50 rounded-lg shadow-inner mt-6 lg:mt-0">
            <h3 class="text-2xl font-bold text-gray-800 mb-4 border-b pb-2 flex justify-between items-center">
                <span id="result-title">Results / History</span>
                <!-- User ID display is critical for multi-user apps -->
                <span id="user-display" class="text-xs font-normal bg-teal-100 text-teal-700 px-2 py-1 rounded-full hidden"></span>
            </h3>

            <!-- Loading Indicator -->
            <div id="loading" class="text-center hidden p-8">
                <div class="animate-spin inline-block w-8 h-8 border-4 border-t-transparent border-teal-500 rounded-full"></div>
                <p class="mt-2 text-teal-600 font-medium">Processing request...</p>
            </div>
            
            <!-- Results Container -->
            <div id="results-container" class="space-y-4 text-gray-700 h-96 overflow-y-auto">
                <p class="text-center text-gray-500 mt-10" id="initial-message">Please log in to start planning your nutrition!</p>
            </div>

            <!-- Citations -->
            <div id="citations" class="mt-4 p-2 bg-gray-100 rounded-lg text-xs text-gray-500 hidden">
                <p class="font-semibold mb-1">Sources:</p>
                <ul id="sources-list" class="list-disc list-inside space-y-1"></ul>
            </div>
        </div>
    </div>

    <script type="module">
        // Global variables provided by the canvas environment
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        // Firebase Initialization
        let app, auth, db, userId;

        if (Object.keys(firebaseConfig).length > 0) {
            app = firebaseApp(firebaseConfig);
            auth = getAuth(app);
            db = getFirestore(app);
            // Log level for debugging
            // setLogLevel('Debug');

            // Set up initial authentication
            const authenticate = async () => {
                try {
                    if (initialAuthToken) {
                        await signInWithCustomToken(auth, initialAuthToken);
                    } else {
                        await signInAnonymously(auth);
                    }
                } catch (e) {
                    console.error("Firebase authentication failed, attempting anonymous sign-in.", e);
                    try {
                        await signInAnonymously(auth);
                    } catch (anonError) {
                         console.error("Anonymous sign-in failed:", anonError);
                    }
                }
            };
            authenticate();
        } else {
            console.error("Firebase configuration not available.");
            document.getElementById('initial-message').textContent = "Error: Firebase configuration is missing. Cannot proceed with login or data persistence.";
        }

        // Gemini API Setup
        const apiKey = ""; 
        const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
        
        // DOM Elements
        const mainContent = document.getElementById('main-content');
        const loading = document.getElementById('loading');
        const resultsContainer = document.getElementById('results-container');
        const citationsDiv = document.getElementById('citations');
        const sourcesList = document.getElementById('sources-list');
        const userDisplay = document.getElementById('user-display');
        const resultTitle = document.getElementById('result-title');

        // State and Routing
        let currentScreen = 'auth'; // 'auth', 'age-gate', 'choice', 'planner', 'search'

        // --- Core Application Flow Control ---

        onAuthStateChanged(auth, async (user) => {
            if (user) {
                userId = user.uid || 'guest-user';
                userDisplay.textContent = `ID: ${userId}`;
                userDisplay.classList.remove('hidden');

                if (currentScreen === 'auth') {
                    // Check if user has already passed the age gate
                    const profileCollection = collection(db, 'artifacts', appId, 'users', userId, 'nutrimate_data');
                    const profileQuery = query(profileCollection, where('type', '==', 'profile'), limit(1));
                    const profileSnap = await getDocs(profileQuery);
                    
                    if (profileSnap.empty || !profileSnap.docs[0].data().age_passed) {
                         renderScreen('age-gate');
                    } else {
                        renderScreen('choice');
                    }
                }
            } else {
                userId = null;
                userDisplay.classList.add('hidden');
                renderScreen('auth'); 
            }
        });

        // Function used by child components to navigate
        window.renderScreen = (screenName, data = null) => {
            currentScreen = screenName;
            mainContent.innerHTML = '';
            resultTitle.textContent = "Results / History";
            // Do not clear resultsContainer here, wait for specific action
            citationsDiv.classList.add('hidden');
            
            switch (screenName) {
                case 'auth':
                    renderAuth();
                    break;
                case 'age-gate':
                    renderAgeGate();
                    break;
                case 'choice':
                    renderChoice();
                    break;
                case 'planner':
                    renderPlanner();
                    break;
                case 'search':
                    renderFoodSearch();
                    break;
            }
            loadHistory();
        };

        // --- Screen Rendering Functions ---

        function renderAuth() {
             mainContent.innerHTML = `
                <div class="p-6 bg-teal-50 border border-teal-200 rounded-xl shadow-lg h-full flex flex-col justify-center">
                    <h2 class="text-4xl font-extrabold text-teal-700 mb-4 text-center">NutriMate</h2>
                    <p class="text-center text-gray-600 mb-8">Your personalized, science-backed nutrition planner.</p>
                    <button id="startButton" 
                            class="w-full bg-teal-600 text-white font-semibold py-4 rounded-xl hover:bg-teal-700 transition duration-300 shadow-xl focus:outline-none focus:ring-4 focus:ring-teal-500 focus:ring-opacity-50 text-lg">
                        Start Planning (Login)
                    </button>
                    <p class="text-xs text-gray-500 mt-4 text-center">You are logging in securely and anonymously. Your history will be saved.</p>
                </div>
            `;
            document.getElementById('startButton').addEventListener('click', () => {
                 if (userId) { 
                    renderScreen('age-gate');
                 } else {
                    document.getElementById('initial-message').textContent = "Authentication is initializing. Please wait a moment.";
                 }
            });
             // Clear results container when showing Auth
            resultsContainer.innerHTML = '<p class="text-center text-gray-500 mt-10" id="initial-message">Please log in to start planning your nutrition!</p>';
        }

        function renderAgeGate() {
             mainContent.innerHTML = `
                <div class="p-6 bg-red-50 border border-red-200 rounded-xl shadow-lg space-y-4">
                    <h2 class="text-2xl font-bold text-red-700 text-center">Age Verification Required</h2>
                    <p class="text-gray-700">NutriMate is designed for users 16 years of age and older. Please enter your birth year to confirm.</p>
                    <input type="number" id="birthYear" placeholder="Enter Birth Year (e.g., 2000)" min="1900" max="${new Date().getFullYear() - 10}" required
                           class="w-full p-3 border border-red-300 rounded-lg focus:ring-red-500 focus:border-red-500 transition duration-150">
                    <div id="ageError" class="text-red-600 text-sm hidden"></div>
                    <button id="verifyAgeButton" 
                            class="w-full bg-red-600 text-white font-semibold py-3 rounded-xl hover:bg-red-700 transition duration-300 shadow-md focus:outline-none focus:ring-4 focus:ring-red-500">
                        Verify Age
                    </button>
                </div>
            `;
            document.getElementById('verifyAgeButton').addEventListener('click', handleAgeVerification);
        }

        function renderChoice() {
            mainContent.innerHTML = `
                <div id="choice-container" class="choice-screen-enter p-4 space-y-6">
                    <h2 class="text-3xl font-extrabold text-teal-700 text-center">What would you like to do?</h2>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        
                        <button id="planButton"
                                class="choice-button bg-teal-600 text-white p-8 rounded-xl shadow-lg flex flex-col items-center">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-10 h-10 mb-3">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z" />
                            </svg>
                            <span class="text-xl font-bold">Generate Meal Plan</span>
                            <span class="text-sm mt-1 opacity-80">Get a full, personalized daily diet plan.</span>
                        </button>

                        <button id="searchButton"
                                class="choice-button bg-yellow-500 text-white p-8 rounded-xl shadow-lg flex flex-col items-center">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-10 h-10 mb-3">
                                <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" />
                            </svg>
                            <span class="text-xl font-bold">Search Food Calories</span>
                            <span class="text-sm mt-1 opacity-80">Check nutrition facts for a single food item.</span>
                        </button>
                    </div>
                </div>
            `;
            // Trigger animation
            setTimeout(() => {
                document.getElementById('choice-container').classList.add('choice-screen-enter-active');
            }, 50);

            document.getElementById('planButton').addEventListener('click', () => renderScreen('planner'));
            document.getElementById('searchButton').addEventListener('click', () => renderScreen('search'));
        }

        function renderPlanner() {
            mainContent.innerHTML = `
                <div class="p-4 border border-gray-100 rounded-lg shadow-inner bg-green-50">
                    <div class="flex justify-between items-center mb-4">
                        <h2 class="text-2xl font-bold text-teal-700">Meal Plan Generator</h2>
                        <button onclick="renderScreen('choice')" class="text-sm text-teal-600 hover:underline">← Back to Choices</button>
                    </div>
                    
                    <form id="plannerForm" class="space-y-4">
                        <input type="text" name="name" placeholder="Enter your name" required
                               class="w-full p-3 border border-green-300 rounded-lg focus:ring-green-500 focus:border-green-500 transition duration-150">
                        <input type="number" name="age" placeholder="Age (years)" required min="16"
                               class="w-full p-3 border border-green-300 rounded-lg focus:ring-green-500 focus:border-green-500 transition duration-150">
                        <input type="number" name="weight" placeholder="Weight (kg)" required min="1"
                               class="w-full p-3 border border-green-300 rounded-lg focus:ring-green-500 focus:border-green-500 transition duration-150">
                        <input type="number" name="height" placeholder="Height (cm)" required min="50"
                               class="w-full p-3 border border-green-300 rounded-lg focus:ring-green-500 focus:border-green-500 transition duration-150">
                        
                        <select name="goal" required
                                class="w-full p-3 border border-green-300 rounded-lg appearance-none bg-white focus:ring-green-500 focus:border-green-500 transition duration-150">
                            <option value="" disabled selected>Choose your goal</option>
                            <option value="Weight Loss">Weight Loss</option>
                            <option value="Maintain">Maintain</option>
                            <option value="Weight Gain">Weight Gain</option>
                        </select>
                        
                        <select name="diet" required
                                class="w-full p-3 border border-green-300 rounded-lg appearance-none bg-white focus:ring-green-500 focus:border-green-500 transition duration-150">
                            <option value="" disabled selected>Select diet type</option>
                            <option value="Vegetarian">Vegetarian (Veg)</option>
                            <option value="Non-Vegetarian">Non-Vegetarian (Non-Veg)</option>
                            <option value="Vegan">Vegan</option>
                        </select>

                        <input type="text" name="allergies" placeholder="Food Allergies/Avoid (e.g., Peanuts, Dairy, Gluten)"
                               class="w-full p-3 border border-green-300 rounded-lg focus:ring-green-500 focus:border-green-500 transition duration-150">
                        
                        <input type="text" name="favorite_food" placeholder="Preferred/Favorite Food (Optional)"
                               class="w-full p-3 border border-green-300 rounded-lg focus:ring-green-500 focus:border-green-500 transition duration-150">

                        <button type="submit" id="generateButton"
                                class="w-full bg-teal-600 text-white font-semibold py-3 rounded-xl hover:bg-teal-700 transition duration-300 shadow-md">
                            Generate Personalized Plan
                        </button>
                    </form>
                </div>
            `;
            document.getElementById('plannerForm').addEventListener('submit', handlePlanSubmit);
        }

        function renderFoodSearch() {
            mainContent.innerHTML = `
                <div class="p-4 border border-gray-100 rounded-lg shadow-inner bg-yellow-50">
                    <div class="flex justify-between items-center mb-4">
                        <h2 class="text-2xl font-bold text-yellow-700">Food Calorie Search</h2>
                        <button onclick="renderScreen('choice')" class="text-sm text-yellow-600 hover:underline">← Back to Choices</button>
                    </div>
                    
                    <form id="searchForm" class="space-y-4">
                        <input type="search" id="foodQuery" placeholder="Enter a food item (e.g., '1 apple', '100g cooked chicken breast')" required
                               class="w-full p-3 border border-yellow-300 rounded-lg focus:ring-yellow-500 focus:border-yellow-500 transition duration-150">
                        
                        <button type="submit" id="searchButton"
                                class="w-full bg-yellow-600 text-white font-semibold py-3 rounded-xl hover:bg-yellow-700 transition duration-300 shadow-md">
                            Search Nutrition Facts
                        </button>
                    </form>
                </div>
            `;
            document.getElementById('searchForm').addEventListener('submit', handleFoodSearch);
        }
        
        // --- Handlers & Logic ---

        async function handleAgeVerification(event) {
            event.preventDefault();
            const birthYearInput = document.getElementById('birthYear');
            const ageError = document.getElementById('ageError');
            const birthYear = parseInt(birthYearInput.value);
            const currentYear = new Date().getFullYear();
            const age = currentYear - birthYear;

            ageError.classList.add('hidden');
            ageError.textContent = '';

            if (isNaN(birthYear) || birthYear.toString().length !== 4) {
                 ageError.textContent = 'Please enter a valid 4-digit year.';
                 ageError.classList.remove('hidden');
                 return;
            }

            if (age < 16) {
                ageError.textContent = `Access denied. You must be 16 or older (Current Age: ${age}).`;
                ageError.classList.remove('hidden');
            } else {
                // Age is verified, save to Firestore and proceed
                try {
                    // Save profile info including age passed flag
                    const docRef = doc(db, 'artifacts', appId, 'users', userId, 'nutrimate_data', 'profile');
                    await setDoc(docRef, { 
                        type: 'profile',
                        birthYear: birthYear, 
                        age: age,
                        age_passed: true,
                        timestamp: serverTimestamp()
                    }, { merge: true });
                    window.renderScreen('choice');
                } catch (e) {
                    console.error("Error saving age verification:", e);
                    ageError.textContent = 'Error saving data. Please try again.';
                    ageError.classList.remove('hidden');
                }
            }
        }

        async function handlePlanSubmit(event) {
            event.preventDefault();
            const formData = new FormData(document.getElementById('plannerForm'));
            const data = Object.fromEntries(formData.entries());

            resultsContainer.innerHTML = '';
            citationsDiv.classList.add('hidden');
            loading.classList.remove('hidden');
            resultTitle.textContent = "Meal Plan Generated";


            const { name, age, weight, height, goal, diet, favorite_food, allergies } = data;

            const tdee = calculateTDEE(
                parseFloat(age),
                parseFloat(weight),
                parseFloat(height),
                goal
            );

            // Construct the detailed prompt
            const favoriteFoodInstruction = favorite_food ? 
                `Also, if possible, incorporate the user's preferred food: ${favorite_food}.` : '';
            const allergyInstruction = allergies ? 
                `IMPORTANT: The user has the following food allergies or must avoid these foods: ${allergies}. Ensure the entire meal plan is 100% free of these items.` : '';

            const systemPrompt = `You are a world-class certified nutritionist and chef. Your task is to generate a comprehensive, personalized, single-day meal plan. The response MUST be formatted strictly using Markdown.`;
            
            const userQuery = `
                Generate a 1-day meal plan for a person with the following details:
                - Health Goal: ${goal}
                - Diet Type: ${diet}
                - Estimated Daily Caloric Need: ${tdee} kcal (This is the target TDEE for the day).

                The meal plan must cover Breakfast, Lunch, Dinner, and 2 Snacks.
                1. Provide a "Best Combo Diet Plan" name/description based on the goal and diet type.
                2. List all ingredients and steps for each meal.
                3. **Crucially, specify the estimated calorie count for every single food item and the total calories for each meal.**
                4. Ensure the total daily calories are close to the target of ${tdee} kcal.
                ${allergyInstruction}
                ${favoriteFoodInstruction}
            `;

            try {
                const result = await callGeminiAPI(systemPrompt, userQuery);
                showResults(result.text, result.sources, tdee);
                
                // Save plan history to Firestore
                await addDoc(collection(db, 'artifacts', appId, 'users', userId, 'nutrimate_data'), {
                    type: 'plan_history',
                    timestamp: serverTimestamp(),
                    input: data,
                    tdee: tdee,
                    plan: result.text,
                    sources: result.sources.map(s => s.uri),
                    summary: `Generated plan for ${goal}, ${diet} diet (${tdee} kcal)`
                });
                loadHistory(); // Reload history after successful save

            } catch (error) {
                console.error("API Call failed:", error);
                showError("The API call failed. Please check your network connection or try again later.");
            } finally {
                loading.classList.add('hidden');
            }
        }
        
        async function handleFoodSearch(event) {
            event.preventDefault();
            const foodQuery = document.getElementById('foodQuery').value.trim();

            if (!foodQuery) return;

            resultsContainer.innerHTML = '';
            citationsDiv.classList.add('hidden');
            loading.classList.remove('hidden');
            resultTitle.textContent = "Food Search Results";

            const systemPrompt = `You are a helpful nutrition assistant. Your task is to provide a comprehensive, accurate nutritional breakdown for the specific food item requested. The response MUST be formatted strictly using Markdown.`;
            
            const userQuery = `
                Find the complete calorie count and full nutritional breakdown (macronutrients, fiber, key vitamins/minerals) for the following food item, including the specified serving size: ${foodQuery}.
                Provide the result in a clear, easy-to-read list format.
            `;
            
            try {
                const result = await callGeminiAPI(systemPrompt, userQuery);
                showResults(result.text, result.sources, null);
                
                // Save search history to Firestore
                await addDoc(collection(db, 'artifacts', appId, 'users', userId, 'nutrimate_data'), {
                    type: 'search_history',
                    timestamp: serverTimestamp(),
                    query: foodQuery,
                    result: result.text.substring(0, 150) + '...',
                    sources: result.sources.map(s => s.uri),
                    summary: `Searched for: ${foodQuery}`
                });
                loadHistory(); // Reload history after successful save
                
            } catch (error) {
                console.error("API Call failed:", error);
                showError("The API call failed. Please check your network connection or try again later.");
            } finally {
                loading.classList.add('hidden');
            }
        }
        
        async function loadHistory() {
            if (!db || !userId) return;

            try {
                // Firestore query: only use WHERE clause (index safe)
                const historyCollection = collection(db, 'artifacts', appId, 'users', userId, 'nutrimate_data');
                const q = query(
                    historyCollection,
                    where('type', 'in', ['plan_history', 'search_history'])
                );
                
                const querySnapshot = await getDocs(q);
                
                // Client-side sorting and limiting to avoid composite index error
                const historyDocs = querySnapshot.docs
                    .map(doc => ({ id: doc.id, data: doc.data() }))
                    .sort((a, b) => {
                        // Safely handle timestamp objects for sorting (descending)
                        const timeA = a.data.timestamp ? a.data.timestamp.seconds : 0;
                        const timeB = b.data.timestamp ? b.data.timestamp.seconds : 0;
                        return timeB - timeA;
                    })
                    .slice(0, 5); // Apply limit of 5 records

                let historyHtml = '<div class="space-y-3 p-2" id="history-container">';
                historyHtml += '<h4 class="font-bold text-gray-700 border-b pb-1">Recent Activity</h4>';

                if (historyDocs.length === 0) {
                    historyHtml += '<p class="text-sm text-gray-500">No history found yet. Actions you take will appear here.</p>';
                } else {
                    historyDocs.forEach(({ data }) => {
                        const time = data.timestamp ? new Date(data.timestamp.seconds * 1000).toLocaleTimeString() : 'N/A';
                        const date = data.timestamp ? new Date(data.timestamp.seconds * 1000).toLocaleDateString() : 'N/A';
                        
                        const bgColor = data.type === 'plan_history' ? 'bg-teal-100' : 'bg-yellow-100';
                        const textColor = data.type === 'plan_history' ? 'text-teal-800' : 'text-yellow-800';

                        historyHtml += `
                            <div class="${bgColor} ${textColor} p-3 rounded-lg shadow-sm text-sm">
                                <p class="font-semibold">${data.type === 'plan_history' ? 'Meal Plan' : 'Food Search'}</p>
                                <p class="text-xs text-gray-600 mb-1">${date} at ${time}</p>
                                <p class="text-xs italic">${data.summary}</p>
                            </div>
                        `;
                    });
                }
                historyHtml += '</div>';
                
                // Only update the results container with history if we are on the choice or auth screen
                if (currentScreen === 'choice' || currentScreen === 'auth' || currentScreen === 'age-gate') {
                    resultsContainer.innerHTML = historyHtml;
                }

            } catch (error) {
                console.error("Error loading history:", error);
                // Fallback message if history fails to load
                if (currentScreen === 'choice' || currentScreen === 'auth' || currentScreen === 'age-gate') {
                     resultsContainer.innerHTML = `<p class="text-red-500 text-sm">Error loading history. ${error.message}</p>`;
                }
            }
        }

        // --- Utility Functions (TDEE, API Calls, Display) ---

        function calculateTDEE(age, weight, height, goal) {
            const bmr = (10 * weight) + (6.25 * height) - (5 * age) + 5;
            let tdee = bmr * 1.375; // Light Activity Multiplier

            if (goal === 'Weight Loss') tdee -= 500;
            if (goal === 'Weight Gain') tdee += 500;
            
            return Math.max(1200, Math.round(tdee));
        }

        const sleep = (ms) => new Promise(resolve => setTimeout(resolve, ms));

        async function fetchWithRetry(url, options, maxRetries = 3) {
            for (let attempt = 0; attempt < maxRetries; attempt++) {
                try {
                    const response = await fetch(url, options);
                    if (response.ok) return response;
                    if (response.status === 429) { 
                        console.warn(`Attempt ${attempt + 1}: Rate limit exceeded (429). Retrying...`);
                        await sleep(Math.pow(2, attempt) * 1000 + Math.random() * 1000); 
                        continue;
                    } 
                    throw new Error(`HTTP error! status: ${response.status}`);
                } catch (error) {
                    console.error(`Attempt ${attempt + 1} failed:`, error);
                    if (attempt === maxRetries - 1) throw error;
                    await sleep(Math.pow(2, attempt) * 1000 + Math.random() * 1000);
                }
            }
        }

        async function callGeminiAPI(systemPrompt, userQuery) {
            const payload = {
                contents: [{ parts: [{ text: userQuery }] }],
                tools: [{ "google_search": {} }],
                systemInstruction: { parts: [{ text: systemPrompt }] },
            };

            const options = {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            };

            const response = await fetchWithRetry(API_URL, options);
            const result = await response.json();
            
            const candidate = result.candidates?.[0];

            if (!candidate || !candidate.content?.parts?.[0]?.text) {
                throw new Error("Could not retrieve a valid response from the API.");
            }

            const text = candidate.content.parts[0].text;
            let sources = [];
            
            const groundingMetadata = candidate.groundingMetadata;
            if (groundingMetadata && groundingMetadata.groundingAttributions) {
                sources = groundingMetadata.groundingAttributions
                    .map(attribution => ({ uri: attribution.web?.uri, title: attribution.web?.title }))
                    .filter(source => source.uri && source.title);
            }

            return { text, sources };
        }

        function showResults(markdownText, sources, tdee) {
            let html = '';
            if (tdee) {
                html += `
                    <div class="p-3 mb-4 bg-teal-100 border-l-4 border-teal-500 text-teal-800 rounded-md">
                        <p class="font-semibold">Estimated Calorie Target (TDEE):</p>
                        <p class="text-xl">${tdee} kcal</p>
                        <p class="text-xs mt-1 text-teal-700">The generated plan aims for this calorie target.</p>
                    </div>
                `;
            }

            // Basic Markdown to HTML conversion
            let processedText = markdownText;
            processedText = processedText.replace(/^#\s(.*?)$/gm, '<h4 class="text-xl font-bold mt-4 mb-2 text-teal-700">$1</h4>');
            processedText = processedText.replace(/^##\s(.*?)$/gm, '<h5 class="text-lg font-bold mt-3 mb-1 text-gray-800">$1</h5>');
            processedText = processedText.replace(/^\*\s(.*?)$/gm, '<li class="ml-4 list-disc">$1</li>');
            processedText = processedText.replace(/^\-\s(.*?)$/gm, '<li class="ml-4 list-disc">$1</li>');
            
            html += `<div class="p-2">${processedText}</div>`;
            
            resultsContainer.innerHTML = html;
            resultsContainer.scrollTop = 0;

            // Display Citations
            sourcesList.innerHTML = '';
            if (sources.length > 0) {
                citationsDiv.classList.remove('hidden');
                sources.forEach((source) => {
                    const li = document.createElement('li');
                    li.innerHTML = `<a href="${source.uri}" target="_blank" class="hover:text-teal-600 underline transition duration-150">${source.title || 'Source'}</a>`;
                    sourcesList.appendChild(li);
                });
            } else {
                citationsDiv.classList.add('hidden');
            }
        }

        function showError(message) {
            resultsContainer.innerHTML = `
                <div class="p-4 bg-red-100 border-l-4 border-red-500 text-red-700 rounded-md" role="alert">
                    <p class="font-bold">Operation Failed!</p>
                    <p>${message}</p>
                </div>
            `;
        }

        // Initialize the screen based on auth state (handled by onAuthStateChanged)
        if (!auth) {
            renderAuth();
        }

    </script>
</body>
</html>

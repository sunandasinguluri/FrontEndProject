
const MOCK_USERS = {
    'student@platform.com': { password: 'userpass', role: 'user', name: 'Alice' },
    'admin@platform.com': { password: 'adminpass', role: 'admin', name: 'Bob' }
};

const MOCK_RESOURCES = [
    { id: 1, title: 'Guide to Software Engineering', path: 'Technology' },
    { id: 2, title: 'Career in Finance: A Roadmap', path: 'Finance' },
    { id: 3, title: 'Connecting with a Counselor 101', path: 'Guidance' }
];

/**
 * Simulates the user login process.
 * @param {string} email - User's email.
 * @param {string} password - User's password.
 * @returns {{isLoggedIn: boolean, user: Object|null}} Login status and user data.
 */
function loginUser(email, password) {
    const userData = MOCK_USERS[email];

    if (userData && userData.password === password) {
        console.log(`\nLogin successful for ${userData.name}. Role: ${userData.role}`);
        return { isLoggedIn: true, user: userData };
    } else {
        console.log('\nLogin failed: Invalid credentials.');
        return { isLoggedIn: false, user: null };
    }
}

/**
 * Handles the 'User' functionality: Access career advice and resources.
 * @param {Object} user - The logged-in user object.
 */
function displayUserDashboard(user) {
    console.log(`\n--- ${user.name}'s Dashboard (User) ---`);
    console.log('1. Explore Career Paths & Resources:');

    // Simulate filtering/displaying resources
    MOCK_RESOURCES.forEach(resource => {
        console.log(`   - [${resource.path}] ${resource.title}`);
    });

   
    console.log('\n2. Schedule Counseling Session:');
    console.log('   - Functionality pending: (Send POST request to backend/open modal)');
    console.log('   - Current counselors available: 3');
}

/**
 * Handles the 'Admin' functionality: Manage resources, track engagement.
 * @param {Object} user - The logged-in user object.
 */
function displayAdminDashboard(user) {
    console.log(`\n--- ${user.name}'s Dashboard (Admin) ---`);
    console.log('1. Manage Career Resources:');
    console.log(`   - Current resources: ${MOCK_RESOURCES.length}`);
    console.log('   - (Functionality: Add, Edit, Delete resources)');

    console.log('\n2. Track User Engagement:');
    console.log('   - Total users: 2 (Mock)');
    console.log('   - Sessions scheduled today: 5 (Mock)');
}

/**
 * Main application entry point to simulate routing.
 * @param {string} email - Email for login.
 * @param {string} password - Password for login.
 */
function runPlatform(email, password) {
    const { isLoggedIn, user } = loginUser(email, password);

    if (isLoggedIn) {
        if (user.role === 'admin') {
            displayAdminDashboard(user);
        } else if (user.role === 'user') {
            displayUserDashboard(user);
        }
    }
}



console.log('--- Platform Test: User Login ---');
runPlatform('student@platform.com', 'userpass');

console.log('\n=======================================');

console.log('--- Platform Test: Admin Login ---');
runPlatform('admin@platform.com', 'adminpass');

console.log('\n=======================================');

console.log('--- Platform Test: Failed Login ---');
runPlatform('unknown@platform.com', 'wrongpass');

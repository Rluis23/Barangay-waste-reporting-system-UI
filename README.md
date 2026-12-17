# Barangay-waste-reporting-system-UI
HTML based UI for reporting waste in the barangay used with smart gadget and internet access

## Source Code

[Brngy_SanIsidro_Waste_Report_System UI.html](https://github.com/user-attachments/files/36503482/Brngy_SanIsidro_Waste_Report_System.UI.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Barangay San Isidro - Waste Report System</title>
    <style>
        /* CSS Variables for Light Theme (Default) */
        :root {
            --primary-green: #2E7D32; 
            --bg-offwhite: #F4F6F4;
            --text-main: #333333;
            --card-bg: #FFFFFF;
            --danger: #D32F2F;
            --border-color: #ccc;
            --table-border: #eee;
            --upload-success-bg: rgba(46, 125, 50, 0.1);
            --modal-overlay: rgba(0, 0, 0, 0.5);
        }

        /* CSS Variables for Dark Theme */
        body.dark-theme {
            --primary-green: #4CAF50; 
            --bg-offwhite: #121212;
            --text-main: #E0E0E0;
            --card-bg: #1E1E1E;
            --border-color: #444444;
            --table-border: #333333;
            --upload-success-bg: rgba(76, 175, 80, 0.2);
            --modal-overlay: rgba(0, 0, 0, 0.7);
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-offwhite);
            color: var(--text-main);
            font-size: 18px; 
            transition: background-color 0.4s ease, color 0.4s ease;
        }

        /* Header styling */
        header {
            background-color: var(--primary-green);
            color: white;
            padding: 1.5rem;
            text-align: center;
            font-size: 1.8rem; 
            font-weight: bold;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            transition: background-color 0.4s ease;
        }

        .back-btn {
            background: none;
            border: none;
            color: white;
            position: absolute;
            left: 1rem;
            cursor: pointer;
            display: none; 
            align-items: center;
            gap: 5px; 
            font-family: inherit;
            padding: 0;
        }
        
        .back-icon { font-size: 1.8rem; line-height: 1; }
        .back-text { font-size: 1rem; font-weight: bold; letter-spacing: 1px; }

        .theme-toggle {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            position: absolute;
            right: 1.5rem;
            cursor: pointer;
            padding: 0;
            transition: transform 0.3s ease;
        }
        .theme-toggle:hover { transform: scale(1.15) rotate(15deg); }

        .container {
            padding: 1.5rem;
            max-width: 600px;
            margin: 0 auto;
        }

        /* View Management */
        .view { display: none; animation: fadeIn 0.3s; }
        .view.active { display: block; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Dashboard Grid */
        .dashboard-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
            margin-top: 1rem;
        }

        .dashboard-card {
            background-color: var(--card-bg);
            border-radius: 20px;
            padding: 2rem 1rem;
            text-align: center;
            font-weight: 600;
            font-size: 1.2rem; 
            cursor: pointer;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border: 2px solid transparent;
            transition: all 0.4s ease, border-color 0.2s ease, transform 0.2s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 140px; 
        }

        .dashboard-card:hover {
            transform: translateY(-5px);
            border-color: var(--primary-green);
            box-shadow: 0 6px 12px rgba(46, 125, 50, 0.15);
        }

        /* Forms and Inputs */
        .page-title { text-align: center; font-size: 1.5rem; margin-bottom: 0.5rem; }
        
        .highlight-warning {
            color: var(--text-main); opacity: 0.8; font-weight: bold;
            text-align: center; font-size: 1rem; margin-bottom: 1.5rem;
        }

        .form-layout { display: flex; flex-wrap: wrap; gap: 1.5rem; }
        .form-col { flex: 1; min-width: 250px; }

        label { display: block; margin-bottom: 0.5rem; font-weight: 600; font-size: 1.1rem; }
        .required-asterisk { color: var(--danger); margin-left: 4px; font-weight: bold; }
        
        .feedback-msg {
            color: var(--danger); font-size: 0.95rem; margin-top: 0.4rem;
            min-height: 1.2rem; font-weight: 600;
        }

        input[type="text"], select {
            width: 100%; padding: 1rem; border: 1px solid var(--border-color);
            border-radius: 8px; box-sizing: border-box; font-family: inherit;
            font-size: 1.1rem; background-color: var(--card-bg); color: var(--text-main);
            transition: background-color 0.4s ease, color 0.4s ease, border-color 0.4s ease;
        }
        input.error-border { border-color: var(--danger) !important; }

        .pin-location-btn {
            color: var(--primary-green); cursor: pointer; font-weight: bold;
            display: inline-flex; align-items: center; margin-top: 0.5rem;
            background: none; border: none; font-size: 1.1rem; padding: 0;
            transition: color 0.4s ease;
        }

        .upload-box {
            border: 2px dashed var(--border-color); border-radius: 8px;
            padding: 2.5rem 1rem; text-align: center; cursor: pointer;
            background-color: var(--card-bg); transition: background-color 0.4s ease, border-color 0.4s ease;
            font-size: 1.1rem;
        }
        .upload-box:hover { border-color: var(--primary-green); }
        
        .upload-options { display: none; margin-top: 1rem; gap: 0.8rem; flex-direction: column; }
        .upload-options.active { display: flex; }

        /* Buttons */
        .btn {
            padding: 1rem 1.2rem; border: none; border-radius: 8px; cursor: pointer;
            font-weight: bold; font-size: 1.2rem; width: 100%;
            transition: opacity 0.2s, background-color 0.4s ease, color 0.4s ease, border-color 0.4s ease;
        }
        .btn:hover { opacity: 0.9; }
        .btn-primary { background-color: var(--primary-green); color: white; }
        .btn-outline { background-color: transparent; border: 2px solid var(--primary-green); color: var(--primary-green); }
        .btn-danger { background-color: var(--danger); color: white; }
        .btn-group { display: flex; gap: 1rem; margin-top: 1rem; }

        .btn:disabled {
            background-color: var(--border-color); color: #777;
            cursor: not-allowed; opacity: 0.6; border: none;
        }

        /* NEW: Modal Popups */
        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background-color: var(--modal-overlay);
            display: none; justify-content: center; align-items: center;
            z-index: 200; /* Higher than header */
            backdrop-filter: blur(3px); /* Fancy blur effect */
        }
        .modal-overlay.active { display: flex; animation: fadeIn 0.2s; }
        
        .modal-content {
            background-color: var(--card-bg);
            padding: 2rem; border-radius: 12px;
            max-width: 400px; width: 90%;
            box-shadow: 0 10px 25px rgba(0,0,0,0.3);
            text-align: center;
        }
        
        .modal-details {
            text-align: left; margin-bottom: 1.5rem; line-height: 1.8;
            font-size: 1.1rem;
        }
        .modal-details strong { color: var(--primary-green); }

        /* Tables */
        .table-container {
            background: var(--card-bg); border-radius: 8px; overflow: hidden;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05); transition: background-color 0.4s ease;
        }
        table { width: 100%; border-collapse: collapse; font-size: 1.1rem; }
        th, td { padding: 1.2rem; text-align: left; border-bottom: 1px solid var(--table-border); transition: border-color 0.4s ease; }
        th { background-color: var(--primary-green); color: white; transition: background-color 0.4s ease;}
        a.link { color: var(--primary-green); text-decoration: none; font-weight: 600; cursor: pointer; transition: color 0.4s ease;}
        a.link:hover { text-decoration: underline; }

        /* Specific Views */
        .success-content { text-align: center; padding: 2rem 0; }
        .success-icon { font-size: 5rem; color: var(--primary-green); margin-bottom: 1rem; transition: color 0.4s ease;}
        .ref-number { font-size: 1.8rem; font-weight: bold; margin: 1rem 0; letter-spacing: 1px; }
        .success-btns { display: flex; justify-content: center; gap: 1rem; margin-top: 2rem; flex-wrap: wrap;}
        
        .map-placeholder {
            width: 100%; height: 300px;
            background: url('https://via.placeholder.com/600x300/e0e0e0/666666?text=Interactive+Map+Area') center/cover;
            border-radius: 8px; display: flex; align-items: center; justify-content: center;
            margin-top: 1rem; filter: brightness(0.9); 
        }

        .text-content { 
            line-height: 1.6; font-size: 1.2rem; background: var(--card-bg); 
            padding: 1.5rem; border-radius: 8px; transition: background-color 0.4s ease;
        }
        .center-text { text-align: center; }
        
        @media (max-width: 480px) {
            .success-btns { flex-direction: column; }
            .btn-group { flex-direction: column-reverse; }
            header { font-size: 1.3rem; padding-left: 3.5rem; padding-right: 3rem; min-height: 50px; } 
            .back-text { display: none; }
            .back-btn { left: 0.8rem; }
            .theme-toggle { right: 0.8rem; font-size: 1.3rem; }
        }
    </style>
</head>
<body>

    <header>
        <button class="back-btn" id="global-back" onclick="navigate('dashboard')">
            <span class="back-icon">←</span>
            <span class="back-text">BACK</span>
        </button>
        Barangay San Isidro
        <button class="theme-toggle" id="theme-toggle-btn" onclick="toggleTheme()" title="Switch to Dark Mode">🌙</button>
    </header>

    <!-- NEW: Cancel Confirmation Modal -->
    <div id="cancel-modal" class="modal-overlay">
        <div class="modal-content">
            <h2 style="margin-top: 0; color: var(--danger);">Cancel Report?</h2>
            <p style="margin-bottom: 2rem;">Are you sure you want to cancel? All the information you entered will be lost.</p>
            <div class="btn-group">
                <button class="btn btn-outline" onclick="closeModal('cancel-modal')">Keep Editing</button>
                <button class="btn btn-danger" onclick="confirmCancel()">Yes, Cancel</button>
            </div>
        </div>
    </div>

    <!-- NEW: Report Details Modal -->
    <div id="details-modal" class="modal-overlay">
        <div class="modal-content">
            <h2 style="margin-top: 0; border-bottom: 2px solid var(--border-color); padding-bottom: 0.5rem;">Report Details</h2>
            <div class="modal-details">
                <p><strong>Reference:</strong> <span id="detail-ref"></span></p>
                <p><strong>Date:</strong> <span id="detail-date"></span></p>
                <p><strong>Location:</strong> <span id="detail-loc"></span></p>
                <p><strong>Waste Type:</strong> <span id="detail-type"></span></p>
                <p><strong>Status:</strong> <span id="detail-status"></span></p>
                <div style="margin-top: 1rem; padding: 1rem; background: var(--bg-offwhite); border-radius: 8px; text-align: center; border: 1px dashed var(--border-color);">
                    📷 <em>Photo Evidence Attached</em>
                </div>
            </div>
            <button class="btn btn-primary" onclick="closeModal('details-modal')">Close Window</button>
        </div>
    </div>

    <div class="container">
        
        <!-- DASHBOARD VIEW -->
        <div id="dashboard" class="view active">
            <div class="dashboard-grid">
                <div class="dashboard-card" onclick="navigate('make-report')">
                    <span style="font-size: 2.5rem; margin-bottom:0.5rem;">📝</span> Make a report
                </div>
                <div class="dashboard-card" onclick="navigate('collection-schedule')">
                    <span style="font-size: 2.5rem; margin-bottom:0.5rem;">🗓️</span> Collection Schedule
                </div>
                <div class="dashboard-card" onclick="navigate('report-tracking')">
                    <span style="font-size: 2.5rem; margin-bottom:0.5rem;">🔍</span> Report Tracking
                </div>
                <div class="dashboard-card" onclick="navigate('about-system')">
                    <span style="font-size: 2.5rem; margin-bottom:0.5rem;">ℹ️</span> About the system
                </div>
            </div>
        </div>

        <!-- MAKE A REPORT VIEW -->
        <div id="make-report" class="view">
            <h2 class="page-title">Provide detailed information about the waste to verify the report</h2>
            <div class="highlight-warning">Fields marked with <span class="required-asterisk">*</span> are required</div>

            <div class="form-layout">
                <!-- Left Column -->
                <div class="form-col">
                    <label for="location">Location <span class="required-asterisk">*</span></label>
                    <input type="text" id="location" placeholder="Enter street or landmark" oninput="validateForm()">
                    <div id="location-feedback" class="feedback-msg"></div>

                    <button class="pin-location-btn" onclick="navigate('map-view')">📍 Pin Location</button>

                    <label for="waste-type" style="margin-top: 1.5rem;">Waste Type <span class="required-asterisk">*</span></label>
                    <select id="waste-type" onchange="validateForm()">
                        <option value="">Select an option</option>
                        <option value="Hazardous">Hazardous</option>
                        <option value="Household">Household</option>
                        <option value="Bulky">Bulky</option>
                    </select>
                    <div id="type-feedback" class="feedback-msg"></div>
                </div>

                <!-- Right Column -->
                <div class="form-col">
                    <label>Photo Evidence <span class="required-asterisk">*</span></label>
                    <div class="upload-box" id="upload-trigger" onclick="toggleUploadOptions()">
                        📷 Click to add photo
                    </div>
                    <div class="upload-options" id="upload-options">
                        <button class="btn btn-outline" onclick="simulateUpload('Upload from device')">Upload from device</button>
                        <button class="btn btn-outline" onclick="simulateUpload('Take Photo')">Take Photo</button>
                    </div>
                    <input type="file" id="hidden-file-input" style="display: none;" accept="image/*" onchange="fileSelected()">
                    <div id="file-status" class="feedback-msg" style="text-align: center; color: var(--primary-green);"></div>
                </div>
            </div>

            <div class="btn-group">
                <!-- Trigger Cancel Modal -->
                <button class="btn btn-outline" onclick="openModal('cancel-modal')">Cancel</button>
                <button id="submit-report-btn" class="btn btn-primary" onclick="submitReport()" disabled>Upload</button>
            </div>
        </div>

        <!-- MAP VIEW -->
        <div id="map-view" class="view">
            <h2 class="page-title">Pin Exact Location</h2>
            <div class="map-placeholder">
                <button class="btn btn-primary" style="width: auto;" onclick="pinConfirmed()">Confirm Location</button>
            </div>
        </div>

        <!-- SUCCESS VIEW -->
        <div id="success-view" class="view">
            <div class="success-content">
                <div class="success-icon">✅</div>
                <h2>REPORT SUCCESSFULLY SUBMITTED</h2>
                <div class="ref-number" id="ref-number-display">REF-12345</div>
            </div>
            <div class="success-btns">
                <!-- Trigger Details Modal for the newest report -->
                <button class="btn btn-outline" style="flex:1" onclick="viewLatestReport()">View details</button>
                <button class="btn btn-primary" style="flex:1" onclick="navigate('dashboard')">Back to dashboard</button>
                <button class="btn btn-outline" style="flex:1" onclick="navigate('report-tracking')">Report Tracking</button>
            </div>
        </div>

        <!-- REPORT TRACKING VIEW -->
        <div id="report-tracking" class="view">
            <h2 class="page-title">My Reports</h2>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Date & Ref</th>
                            <th>Status</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="tracking-table-body">
                        <!-- Hardcoded examples updated to trigger the details modal -->
                        <tr>
                            <td>May 12, 2026 <br><small style="opacity: 0.7;">BSI-849201</small></td>
                            <td><span style="color: #F57C00; font-weight: bold;">Pending</span></td>
                            <td><a class="link" onclick="openReportDetails('BSI-849201', 'May 12, 2026', 'San Roque St.', 'Bulky', 'Pending')">view details</a></td>
                        </tr>
                        <tr>
                            <td>May 10, 2026 <br><small style="opacity: 0.7;">BSI-239103</small></td>
                            <td><span style="color: var(--primary-green); font-weight: bold;">Resolved</span></td>
                            <td><a class="link" onclick="openReportDetails('BSI-239103', 'May 10, 2026', 'Mabini Extension', 'Household', 'Resolved')">view details</a></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <!-- COLLECTION SCHEDULE VIEW -->
        <div id="collection-schedule" class="view">
            <h2 class="page-title">Garbage Collection Schedule</h2>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Location / Zone</th>
                            <th>Time & Day</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Zone 1 (San Roque, Mabini)</td>
                            <td>Mondays, 6:00 AM - 9:00 AM</td>
                        </tr>
                        <tr>
                            <td>Zone 2 (Quezon, Rizal)</td>
                            <td>Wednesdays, 7:00 AM - 10:00 AM</td>
                        </tr>
                        <tr>
                            <td>Main Highway</td>
                            <td>Daily, 5:00 AM</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <!-- ABOUT SYSTEM VIEW -->
        <div id="about-system" class="view">
            <div class="text-content">
                <p>Empowering San Isidro residents to keep our community clean. Report uncollected waste in seconds, upload photos for faster action, and track the real-time status of your request directly from your phone.</p>
                <p>No more long waits or multiple visits to the barangay hall. It is just a cleaner, greener neighborhood for everyone.</p>
                <p style="text-align: center; margin-top: 2rem;">
                    <a class="link" onclick="navigate('contact-us')">contact us</a>
                </p>
            </div>
        </div>

        <!-- CONTACT US VIEW -->
        <div id="contact-us" class="view">
            <div class="text-content center-text">
                <h3>HCI-IAC Finals</h3>
                <p>Members:</p>
                <p><strong>ICARO, Ralph Joaquin M.</strong></p>
                <p><strong>SEGUIN Ram Luis. L</strong></p>
            </div>
        </div>

    </div>

    <script>
        // --- Modal Logic ---
        function openModal(modalId) {
            document.getElementById(modalId).classList.add('active');
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.remove('active');
        }

        function confirmCancel() {
            closeModal('cancel-modal');
            navigate('dashboard');
        }

        function openReportDetails(ref, date, loc, type, status) {
            document.getElementById('detail-ref').innerText = ref;
            document.getElementById('detail-date').innerText = date;
            document.getElementById('detail-loc').innerText = loc;
            document.getElementById('detail-type').innerText = type;
            
            // Apply color to status text based on what it is
            const statusEl = document.getElementById('detail-status');
            statusEl.innerText = status;
            statusEl.style.color = status === 'Resolved' ? 'var(--primary-green)' : '#F57C00';
            statusEl.style.fontWeight = 'bold';

            openModal('details-modal');
        }

        // Variable to store the most recently submitted report globally
        let latestSubmittedReport = null;

        function viewLatestReport() {
            if (latestSubmittedReport) {
                openReportDetails(
                    latestSubmittedReport.ref, 
                    latestSubmittedReport.date, 
                    latestSubmittedReport.loc, 
                    latestSubmittedReport.type, 
                    latestSubmittedReport.status
                );
            }
        }

        // Theme Toggle Logic
        function toggleTheme() {
            document.body.classList.toggle('dark-theme');
            const toggleBtn = document.getElementById('theme-toggle-btn');
            
            if (document.body.classList.contains('dark-theme')) {
                toggleBtn.innerText = '☀️';
                toggleBtn.title = 'Switch to Light Mode';
            } else {
                toggleBtn.innerText = '🌙';
                toggleBtn.title = 'Switch to Dark Mode';
            }
        }

        // Navigation logic
        function navigate(viewId) {
            document.querySelectorAll('.view').forEach(el => el.classList.remove('active'));
            document.getElementById(viewId).classList.add('active');
            
            const backBtn = document.getElementById('global-back');
            if(viewId === 'dashboard') {
                backBtn.style.display = 'none';
                resetForm(); 
            } else {
                backBtn.style.display = 'inline-flex'; 
                
                if(viewId === 'map-view') {
                    backBtn.setAttribute('onclick', "navigate('make-report')");
                } else if(viewId === 'contact-us') {
                    backBtn.setAttribute('onclick', "navigate('about-system')");
                } else {
                    backBtn.setAttribute('onclick', "navigate('dashboard')");
                }
            }
        }

        // Map selection logic
        function pinConfirmed() {
            document.getElementById('location').value = "Pinned Location (Lat: 14.6, Lng: 121.0)";
            validateForm(); 
            navigate('make-report');
        }

        // Upload UI logic
        let fileUploaded = false;
        function toggleUploadOptions() {
            const options = document.getElementById('upload-options');
            options.classList.toggle('active');
        }

        function simulateUpload(method) {
            const fileInput = document.getElementById('hidden-file-input');
            if(method === 'Take Photo') {
                fileInput.setAttribute('capture', 'environment');
            } else {
                fileInput.removeAttribute('capture');
            }
            fileInput.click();
            document.getElementById('upload-options').classList.remove('active');
        }

        function fileSelected() {
            fileUploaded = true;
            const uploadTrigger = document.getElementById('upload-trigger');
            uploadTrigger.style.borderColor = "var(--primary-green)";
            uploadTrigger.style.backgroundColor = "var(--upload-success-bg)";
            document.getElementById('file-status').innerText = "Image attached successfully ✓";
            validateForm(); 
        }

        // Real-Time Form Validation
        function validateForm() {
            const locInput = document.getElementById('location');
            const typeInput = document.getElementById('waste-type');
            const submitBtn = document.getElementById('submit-report-btn');
            
            const locFeedback = document.getElementById('location-feedback');

            let isValid = true;

            if (locInput.value.length > 0 && locInput.value.trim().length < 5) {
                locFeedback.innerText = "Invalid input: Please provide a more detailed location.";
                locInput.classList.add('error-border');
                isValid = false;
            } else {
                locFeedback.innerText = "";
                locInput.classList.remove('error-border');
                if (locInput.value.trim().length === 0) isValid = false;
            }

            if (typeInput.value === "") isValid = false;
            if (!fileUploaded) isValid = false;

            submitBtn.disabled = !isValid;
        }

        // Form Submission
        function submitReport() {
            const loc = document.getElementById('location').value;
            const type = document.getElementById('waste-type').value;

            // Generate Random Reference Number
            const refNum = "BSI-" + Math.floor(100000 + Math.random() * 900000);
            document.getElementById('ref-number-display').innerText = refNum;

            const today = new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
            
            // Save the data globally so the Success Screen's "View Details" button can use it
            latestSubmittedReport = {
                ref: refNum,
                date: today,
                loc: loc,
                type: type,
                status: 'Pending'
            };

            // Dynamically add to the Report Tracking Table
            const tableBody = document.getElementById('tracking-table-body');
            const newRow = document.createElement('tr');
            
            // Notice we use the openReportDetails function here now!
            // We replace single quotes in loc to prevent breaking the HTML string
            newRow.innerHTML = `
                <td>${today} <br><small style="opacity: 0.7;">${refNum}</small></td>
                <td><span style="color: #F57C00; font-weight: bold;">Pending</span></td>
                <td><a class="link" onclick="openReportDetails('${refNum}', '${today}', '${loc.replace(/'/g, "\\'")}', '${type}', 'Pending')">view details</a></td>
            `;
            
            tableBody.insertBefore(newRow, tableBody.firstChild);

            navigate('success-view');
        }

        // Reset the form
        function resetForm() {
            const locInput = document.getElementById('location');
            locInput.value = "";
            locInput.classList.remove('error-border');
            document.getElementById('location-feedback').innerText = "";

            document.getElementById('waste-type').value = "";
            
            fileUploaded = false;
            const uploadTrigger = document.getElementById('upload-trigger');
            uploadTrigger.style.borderColor = "var(--border-color)";
            uploadTrigger.style.backgroundColor = "var(--card-bg)";
            
            document.getElementById('file-status').innerText = "";
            document.getElementById('hidden-file-input').value = "";

            document.getElementById('submit-report-btn').disabled = true;
        }
    </script>
</body>
</html>

> Note: No backend connected, only used for the user interface

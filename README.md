<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tempahan Bilik Khas - Sekolah Rendah</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
        }
        
        .gradient-header {
            background: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
        }
        
        .card-shadow {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }
        
        .diagonal-header {
            background: linear-gradient(to top right, #f3f4f6 49.5%, #374151 49.5%, #374151 50.5%, #f3f4f6 50.5%);
            position: relative;
        }
        
        .diagonal-text-top {
            position: absolute;
            top: 8px;
            right: 8px;
            font-size: 0.75rem;
            font-weight: 600;
            color: #374151;
        }
        
        .diagonal-text-bottom {
            position: absolute;
            bottom: 8px;
            left: 8px;
            font-size: 0.75rem;
            font-weight: 600;
            color: #374151;
        }
        
        .time-header {
            background: linear-gradient(135deg, #06b6d4, #0891b2);
            color: white;
        }
        
        .day-header {
            background: linear-gradient(135deg, #3b82f6, #2563eb);
            color: white;
        }
        
        .slot-free {
            background: white;
            border: 2px solid #e5e7eb;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        .slot-free:hover {
            background: #f0f9ff;
            border-color: #06b6d4;
            transform: translateY(-1px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        .slot-booked {
            background: linear-gradient(135deg, #dbeafe, #bfdbfe);
            border: 2px solid #3b82f6;
            cursor: pointer;
        }
        
        .slot-booked:hover {
            background: linear-gradient(135deg, #bfdbfe, #93c5fd);
        }
        
        .slot-non-bookable {
            background: linear-gradient(135deg, #f3f4f6, #e5e7eb);
            border: 2px solid #9ca3af;
            color: #6b7280;
            cursor: not-allowed;
        }
        
        .slot-selected {
            background: linear-gradient(135deg, #fef3c7, #fde68a);
            border: 2px solid #f59e0b;
            box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.3);
        }
        
        .rehat-vertical {
            writing-mode: vertical-rl;
            text-orientation: mixed;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            letter-spacing: 2px;
        }
        
        .toast {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            transform: translateX(100%);
            transition: transform 0.3s ease;
        }
        
        .toast.show {
            transform: translateX(0);
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1000;
        }
        
        .modal.show {
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .timetable-grid {
            display: grid;
            grid-template-columns: 120px repeat(12, 1fr);
            gap: 2px;
            min-width: 1200px;
        }
        
        .grid-cell {
            min-height: 60px;
            padding: 8px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            font-size: 0.875rem;
            font-weight: 500;
        }
        
        .admin-tab {
            transition: all 0.2s ease;
        }
        
        .admin-tab.active {
            background: linear-gradient(135deg, #06b6d4, #0891b2);
            color: white;
        }
        
        @media (max-width: 768px) {
            .timetable-grid {
                grid-template-columns: 80px repeat(12, minmax(80px, 1fr));
                min-width: 1000px;
            }
            
            .grid-cell {
                min-height: 50px;
                padding: 4px;
                font-size: 0.75rem;
            }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-cyan-50 min-h-screen">
    <!-- Header -->
    <header class="gradient-header text-white shadow-lg">
        <div class="container mx-auto px-4 py-6">
            <div class="flex flex-col md:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-3">
                    <div class="bg-white p-2 rounded-full">
                        <img src="https://i.postimg.cc/mkXD1J7B/semat-04.png" alt="Logo SK Masjid Tanah (Integrasi)" class="w-12 h-12 object-contain" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                        <div class="w-12 h-12 bg-cyan-600 rounded-full flex items-center justify-center text-white font-bold text-lg" style="display: none;">SK</div>
                    </div>
                    <div>
                        <h1 class="text-2xl font-bold">Tempahan Bilik Khas</h1>
                        <p class="text-cyan-100">SK MASJID TANAH (INTEGRASI)</p>
                    </div>
                </div>
                
                <div class="flex flex-wrap items-center gap-3">
                    <div class="flex items-center gap-2">
                        <label class="text-sm font-medium">Pilih Bilik:</label>
                        <select id="roomSelector" class="bg-white text-gray-800 px-4 py-2 rounded-lg font-medium shadow-md border-0 focus:ring-2 focus:ring-cyan-300">
                            <option value="makmal-komputer">Makmal Komputer</option>
                            <option value="bilik-sains">Bilik Sains</option>
                            <option value="bilik-bahasa">Bilik Bahasa</option>
                            <option value="bilik-akses">Bilik Akses</option>
                        </select>
                    </div>
                    
                    <button id="adminBtn" class="bg-yellow-400 hover:bg-yellow-500 text-gray-800 px-4 py-2 rounded-lg font-medium shadow-md transition-colors">
                        ⚙️ Panel Admin
                    </button>
                    
                    <button id="currentWeekBtn" class="bg-green-400 hover:bg-green-500 text-gray-800 px-4 py-2 rounded-lg font-medium shadow-md transition-colors">
                        📅 Minggu Ini
                    </button>
                    
                    <button id="syncBtn" class="bg-blue-400 hover:bg-blue-500 text-gray-800 px-4 py-2 rounded-lg font-medium shadow-md transition-colors">
                        🔄 Sync Data
                    </button>
                    
                    <div id="connectionStatus" class="flex items-center gap-2 text-sm">
                        <div id="statusIndicator" class="w-3 h-3 rounded-full bg-green-400"></div>
                        <span id="statusText">LocalStorage</span>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8">
        <!-- Week Display -->
        <div class="bg-white rounded-xl card-shadow p-6 mb-8">
            <div class="flex flex-col md:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-4">
                    <button id="prevWeekBtn" class="bg-cyan-500 hover:bg-cyan-600 text-white p-3 rounded-lg transition-colors shadow-md">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M12.707 5.293a1 1 0 010 1.414L9.414 10l3.293 3.293a1 1 0 01-1.414 1.414l-4-4a1 1 0 010-1.414l4-4a1 1 0 011.414 0z" clip-rule="evenodd"/>
                        </svg>
                    </button>
                    
                    <div class="text-center">
                        <h2 id="weekDisplay" class="text-xl font-bold text-gray-800"></h2>
                        <p class="text-gray-600">Jadual Mingguan</p>
                    </div>
                    
                    <button id="nextWeekBtn" class="bg-cyan-500 hover:bg-cyan-600 text-white p-3 rounded-lg transition-colors shadow-md">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z" clip-rule="evenodd"/>
                        </svg>
                    </button>
                </div>
                
                <div class="flex flex-wrap gap-2 text-sm">
                    <div class="flex items-center gap-2">
                        <div class="w-4 h-4 bg-white border-2 border-gray-300 rounded"></div>
                        <span>Kosong</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <div class="w-4 h-4 bg-blue-200 border-2 border-blue-500 rounded"></div>
                        <span>Ditempah</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <div class="w-4 h-4 bg-gray-200 border-2 border-gray-500 rounded"></div>
                        <span>Tidak Boleh Tempah</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <div class="w-4 h-4 bg-yellow-200 border-2 border-yellow-500 rounded"></div>
                        <span>Dipilih</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- Selected Slots Info -->
        <div id="selectedSlotsInfo" class="bg-white rounded-xl card-shadow p-6 mb-6 hidden">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-gray-800">📋 Slot Dipilih</h3>
                <div class="flex gap-2">
                    <button id="clearSelectionBtn" class="bg-gray-500 hover:bg-gray-600 text-white px-4 py-2 rounded-lg font-medium transition-colors">
                        🗑️ Kosongkan
                    </button>
                    <button id="bookSelectedBtn" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg font-medium transition-colors">
                        📝 Tempah Slot
                    </button>
                </div>
            </div>
            <div id="selectedSlotsList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                <!-- Selected slots will be shown here -->
            </div>
        </div>

        <!-- Timetable -->
        <div class="bg-white rounded-xl card-shadow p-6 overflow-x-auto">
            <div id="timetableContainer" class="timetable-grid">
                <!-- Grid will be populated by JavaScript -->
            </div>
        </div>
    </main>

    <!-- Booking Modal -->
    <div id="bookingModal" class="modal">
        <div class="bg-white rounded-xl p-6 max-w-md w-full mx-4 card-shadow">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-gray-800">Tempah Slot</h3>
                <button id="closeBookingModal" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd"/>
                    </svg>
                </button>
            </div>
            
            <div id="bookingSlotInfo" class="bg-cyan-50 p-3 rounded-lg mb-4 text-sm">
                <!-- Slot info will be populated -->
            </div>
            
            <form id="bookingForm" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nama Guru</label>
                    <select id="teacherName" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" required>
                        <option value="">Pilih Guru</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Mata Pelajaran</label>
                    <select id="subject" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" required>
                        <option value="">Pilih Mata Pelajaran</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Kelas</label>
                    <select id="className" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" required>
                        <option value="">Pilih Kelas</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nota (pilihan)</label>
                    <textarea id="notes" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" rows="2" placeholder="Nota (pilihan)"></textarea>
                </div>
                
                <div class="flex gap-3 pt-4">
                    <button type="submit" class="flex-1 bg-cyan-600 hover:bg-cyan-700 text-white py-2 px-4 rounded-lg font-medium transition-colors">
                        Tempah
                    </button>
                    <button type="button" id="cancelBooking" class="flex-1 bg-gray-300 hover:bg-gray-400 text-gray-700 py-2 px-4 rounded-lg font-medium transition-colors">
                        Tutup
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Edit Booking Modal -->
    <div id="editBookingModal" class="modal">
        <div class="bg-white rounded-xl p-6 max-w-md w-full mx-4 card-shadow">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-gray-800">Edit Tempahan</h3>
                <button id="closeEditModal" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd"/>
                    </svg>
                </button>
            </div>
            
            <div id="editSlotInfo" class="bg-blue-50 p-3 rounded-lg mb-4 text-sm">
                <!-- Edit slot info will be populated -->
            </div>
            
            <form id="editBookingForm" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Mata Pelajaran</label>
                    <select id="editSubject" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" required>
                        <option value="">Pilih Mata Pelajaran</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Kelas</label>
                    <select id="editClassName" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" required>
                        <option value="">Pilih Kelas</option>
                    </select>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nota</label>
                    <textarea id="editNotes" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" rows="2"></textarea>
                </div>
                
                <div class="flex gap-3 pt-4">
                    <button type="submit" class="flex-1 bg-green-600 hover:bg-green-700 text-white py-2 px-4 rounded-lg font-medium transition-colors">
                        Simpan
                    </button>
                    <button type="button" id="deleteBooking" class="flex-1 bg-red-600 hover:bg-red-700 text-white py-2 px-4 rounded-lg font-medium transition-colors">
                        Padam
                    </button>
                    <button type="button" id="cancelEdit" class="flex-1 bg-gray-300 hover:bg-gray-400 text-gray-700 py-2 px-4 rounded-lg font-medium transition-colors">
                        Tutup
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Admin Panel Modal -->
    <div id="adminModal" class="modal">
        <div class="bg-white rounded-xl max-w-5xl w-full mx-4 card-shadow max-h-[90vh] overflow-hidden flex flex-col">
            <div class="flex items-center justify-between p-6 border-b">
                <h3 class="text-xl font-bold text-gray-800">Panel Admin</h3>
                <button id="closeAdminModal" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd"/>
                    </svg>
                </button>
            </div>
            
            <div class="flex border-b">
                <button class="admin-tab active px-6 py-3 font-medium" data-tab="history">📋 Sejarah Tempahan</button>
                <button class="admin-tab px-6 py-3 font-medium" data-tab="teachers">👨‍🏫 Urus Guru</button>
                <button class="admin-tab px-6 py-3 font-medium" data-tab="subjects">📚 Urus Mata Pelajaran</button>
                <button class="admin-tab px-6 py-3 font-medium" data-tab="classes">🏫 Urus Kelas</button>
                <button class="admin-tab px-6 py-3 font-medium" data-tab="rooms">🏫 Urus Bilik Khas</button>
                <button class="admin-tab px-6 py-3 font-medium" data-tab="csv">📊 Import Excel</button>
                <button class="admin-tab px-6 py-3 font-medium" data-tab="reset">🔄 Padam Semua Data</button>
            </div>
            
            <div class="flex-1 overflow-y-auto p-6">
                <!-- History Tab -->
                <div id="historyTab" class="admin-content">
                    <div class="mb-6">
                        <h4 class="text-lg font-semibold mb-3">📋 Sejarah Tempahan</h4>
                        
                        <div class="mb-4 flex flex-wrap gap-4">
                            <div class="flex items-center gap-2">
                                <label class="text-sm font-medium">Filter Bilik:</label>
                                <select id="historyRoomFilter" class="px-3 py-2 border border-gray-300 rounded-lg text-sm">
                                    <option value="">Semua Bilik</option>
                                </select>
                            </div>
                            
                            <div class="flex items-center gap-2">
                                <label class="text-sm font-medium">Filter Guru:</label>
                                <select id="historyTeacherFilter" class="px-3 py-2 border border-gray-300 rounded-lg text-sm">
                                    <option value="">Semua Guru</option>
                                </select>
                            </div>
                            
                            <button id="clearHistoryFilters" class="bg-gray-500 hover:bg-gray-600 text-white px-4 py-2 rounded-lg text-sm transition-colors">
                                🔄 Reset Filter
                            </button>
                        </div>
                        
                        <div id="historyStats" class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-6">
                            <!-- Stats will be populated here -->
                        </div>
                        
                        <div id="historyList" class="space-y-4">
                            <!-- History will be populated here -->
                        </div>
                    </div>
                </div>
                
                <!-- Teachers Tab -->
                <div id="teachersTab" class="admin-content hidden">
                    <div class="mb-6">
                        <h4 class="text-lg font-semibold mb-3">Urus Guru</h4>
                        
                        <div class="bg-blue-50 p-4 rounded-lg mb-4">
                            <h5 class="font-medium mb-3">Tambah Guru Baru</h5>
                            <div class="flex gap-3">
                                <input type="text" id="newTeacherName" placeholder="Nama Guru" class="flex-1 px-3 py-2 border border-gray-300 rounded-lg">
                                <button id="addTeacherBtn" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg font-medium transition-colors">
                                    Tambah
                                </button>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="teachersList">
                            <!-- Teachers will be populated here -->
                        </div>
                    </div>
                </div>
                
                <!-- Subjects Tab -->
                <div id="subjectsTab" class="admin-content hidden">
                    <div class="mb-6">
                        <h4 class="text-lg font-semibold mb-3">Urus Mata Pelajaran</h4>
                        
                        <div class="bg-green-50 p-4 rounded-lg mb-4">
                            <h5 class="font-medium mb-3">Tambah Mata Pelajaran Baru</h5>
                            <div class="flex gap-3">
                                <input type="text" id="newSubjectName" placeholder="Nama Mata Pelajaran" class="flex-1 px-3 py-2 border border-gray-300 rounded-lg">
                                <button id="addSubjectBtn" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg font-medium transition-colors">
                                    Tambah
                                </button>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="subjectsList">
                            <!-- Subjects will be populated here -->
                        </div>
                    </div>
                </div>
                
                <!-- Classes Tab -->
                <div id="classesTab" class="admin-content hidden">
                    <div class="mb-6">
                        <h4 class="text-lg font-semibold mb-3">Urus Kelas</h4>
                        
                        <div class="bg-purple-50 p-4 rounded-lg mb-4">
                            <h5 class="font-medium mb-3">Tambah Kelas Baru</h5>
                            <div class="flex gap-3">
                                <select id="newClassYear" class="px-3 py-2 border border-gray-300 rounded-lg">
                                    <option value="">Pilih Tahun</option>
                                    <option value="1">Tahun 1</option>
                                    <option value="2">Tahun 2</option>
                                    <option value="3">Tahun 3</option>
                                    <option value="4">Tahun 4</option>
                                    <option value="5">Tahun 5</option>
                                    <option value="6">Tahun 6</option>
                                </select>
                                <input type="text" id="newClassName" placeholder="Nama Kelas (cth: Cempaka, Mawar)" class="flex-1 px-3 py-2 border border-gray-300 rounded-lg">
                                <button id="addClassBtn" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg font-medium transition-colors">
                                    Tambah
                                </button>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="classesList">
                            <!-- Classes will be populated here -->
                        </div>
                    </div>
                </div>
                
                <!-- Rooms Tab -->
                <div id="roomsTab" class="admin-content hidden">
                    <div class="mb-6">
                        <h4 class="text-lg font-semibold mb-3">Urus Bilik Khas</h4>
                        
                        <div class="bg-indigo-50 p-4 rounded-lg mb-4">
                            <h5 class="font-medium mb-3">Tambah Bilik Khas Baru</h5>
                            <div class="flex gap-3">
                                <input type="text" id="newRoomId" placeholder="ID Bilik (cth: bilik-muzik)" class="flex-1 px-3 py-2 border border-gray-300 rounded-lg">
                                <input type="text" id="newRoomName" placeholder="Nama Bilik (cth: Bilik Muzik)" class="flex-1 px-3 py-2 border border-gray-300 rounded-lg">
                                <button id="addRoomBtn" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg font-medium transition-colors">
                                    Tambah
                                </button>
                            </div>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4" id="roomsList">
                            <!-- Rooms will be populated here -->
                        </div>
                    </div>
                </div>
                
                <!-- Excel Upload Tab -->
                <div id="csvTab" class="admin-content hidden">
                    <div class="mb-6">
                        <h4 class="text-lg font-semibold mb-3">📊 Import Data Excel/CSV</h4>
                        
                        <div class="bg-blue-50 p-6 rounded-lg mb-6">
                            <h5 class="font-medium mb-4">📋 Format Excel/CSV yang Diperlukan</h5>
                            <div class="bg-white p-4 rounded border mb-4">
                                <h6 class="font-medium text-blue-700 mb-3">📊 Format Gabungan (guru, kelas, mata pelajaran)</h6>
                                <div class="text-sm font-mono bg-gray-100 p-3 rounded mb-3">
                                    <div class="font-bold mb-2">Baris 1 (Header):</div>
                                    guru,kelas,mata_pelajaran<br><br>
                                    <div class="font-bold mb-2">Contoh Data:</div>
                                    Cikgu Ahmad,1 Cempaka,Bahasa Melayu<br>
                                    Cikgu Ahmad,1 Cempaka,Matematik<br>
                                    Cikgu Ahmad,2 Mawar,Sains<br>
                                    Cikgu Siti,3 Melati,Bahasa Inggeris<br>
                                    Cikgu Siti,3 Melati,Sejarah<br>
                                    Cikgu Rahman,4 Orkid,Matematik
                                </div>
                                <div class="text-sm text-blue-700">
                                    <p><strong>Nota Penting:</strong></p>
                                    <ul class="list-disc list-inside mt-2 space-y-1">
                                        <li>Baris pertama mesti header: <code>guru,kelas,mata_pelajaran</code></li>
                                        <li>Nama guru yang sama akan digabungkan secara automatik</li>
                                        <li>Sistem akan mengekstrak senarai guru, kelas dan mata pelajaran unik</li>
                                        <li>Format kelas: "Tahun NamaKelas" (contoh: "1 Cempaka", "2 Mawar")</li>
                                        <li>Boleh upload fail .xlsx, .xls atau .csv</li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                        
                        <div class="bg-gradient-to-r from-green-50 to-blue-50 p-6 rounded-lg">
                            <h5 class="font-medium mb-4 text-gray-800">📤 Upload Fail Data</h5>
                            <div class="space-y-4">
                                <input type="file" id="unifiedDataFile" accept=".xlsx,.xls,.csv" class="w-full px-4 py-3 border-2 border-dashed border-gray-300 rounded-lg text-sm hover:border-blue-400 transition-colors">
                                <button id="uploadUnifiedBtn" class="w-full bg-gradient-to-r from-green-600 to-blue-600 hover:from-green-700 hover:to-blue-700 text-white px-6 py-3 rounded-lg font-medium transition-colors shadow-md">
                                    📊 Proses & Import Data
                                </button>
                            </div>
                        </div>
                        
                        <div class="mt-6 p-4 bg-yellow-50 rounded-lg">
                            <h5 class="font-medium mb-2 text-yellow-800">⚠️ Amaran</h5>
                            <p class="text-sm text-yellow-700">Import data akan <strong>menggantikan</strong> data sedia ada. Pastikan anda membuat sandaran jika perlu. Data akan disimpan ke LocalStorage dan Firestore.</p>
                        </div>
                        
                        <!-- Preview Section -->
                        <div id="dataPreview" class="mt-6 hidden">
                            <h5 class="font-medium mb-3 text-gray-800">👀 Pratonton Data</h5>
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                                <div class="bg-green-50 p-4 rounded-lg">
                                    <h6 class="font-medium text-green-800 mb-2">👨‍🏫 Guru Dijumpai</h6>
                                    <div id="previewTeachers" class="text-sm text-green-700 max-h-32 overflow-y-auto"></div>
                                </div>
                                <div class="bg-blue-50 p-4 rounded-lg">
                                    <h6 class="font-medium text-blue-800 mb-2">🏫 Kelas Dijumpai</h6>
                                    <div id="previewClasses" class="text-sm text-blue-700 max-h-32 overflow-y-auto"></div>
                                </div>
                                <div class="bg-purple-50 p-4 rounded-lg">
                                    <h6 class="font-medium text-purple-800 mb-2">📚 Mata Pelajaran Dijumpai</h6>
                                    <div id="previewSubjects" class="text-sm text-purple-700 max-h-32 overflow-y-auto"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Reset Tab -->
                <div id="resetTab" class="admin-content hidden">
                    <div class="text-center py-8">
                        <div class="mb-6">
                            <div class="bg-red-100 p-4 rounded-full w-20 h-20 mx-auto mb-4 flex items-center justify-center">
                                <svg class="w-10 h-10 text-red-600" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"/>
                                </svg>
                            </div>
                            <h4 class="text-xl font-bold text-gray-800 mb-2">Padam Semua Data</h4>
                            <p class="text-gray-600 mb-6">Pilih data yang ingin dipadam sepenuhnya. Tindakan ini tidak boleh dibatalkan.</p>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 max-w-md mx-auto">
                            <button id="resetBookingsBtn" class="bg-red-600 hover:bg-red-700 text-white px-6 py-3 rounded-lg font-medium transition-colors">
                                🗑️ Padam Semua Tempahan
                            </button>
                            <button id="resetTeachersBtn" class="bg-orange-600 hover:bg-orange-700 text-white px-6 py-3 rounded-lg font-medium transition-colors">
                                👨‍🏫 Padam Semua Guru
                            </button>
                            <button id="resetSubjectsBtn" class="bg-yellow-600 hover:bg-yellow-700 text-white px-6 py-3 rounded-lg font-medium transition-colors">
                                📚 Padam Semua Mata Pelajaran
                            </button>
                            <button id="resetClassesBtn" class="bg-purple-600 hover:bg-purple-700 text-white px-6 py-3 rounded-lg font-medium transition-colors">
                                🏫 Padam Semua Kelas
                            </button>
                        </div>
                        
                        <div class="mt-8">
                            <button id="resetAllBtn" class="bg-gray-800 hover:bg-gray-900 text-white px-8 py-4 rounded-lg font-bold text-lg transition-colors">
                                ⚠️ Padam Semua Data
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Edit Teacher Modal -->
    <div id="editTeacherModal" class="modal">
        <div class="bg-white rounded-xl p-6 max-w-md w-full mx-4 card-shadow">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-gray-800">✏️ Edit Guru</h3>
                <button id="closeEditTeacherModal" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd"/>
                    </svg>
                </button>
            </div>
            
            <form id="editTeacherForm" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nama Guru</label>
                    <input type="text" id="editTeacherName" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500" required>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Kelas yang Diajar</label>
                    <div id="editTeacherClasses" class="space-y-2 max-h-32 overflow-y-auto border border-gray-200 rounded-lg p-2">
                        <!-- Classes checkboxes will be populated here -->
                    </div>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Mata Pelajaran yang Diajar</label>
                    <div id="editTeacherSubjects" class="space-y-2 max-h-32 overflow-y-auto border border-gray-200 rounded-lg p-2">
                        <!-- Subjects checkboxes will be populated here -->
                    </div>
                </div>
                
                <div class="flex gap-3 pt-4">
                    <button type="submit" class="flex-1 bg-green-600 hover:bg-green-700 text-white py-2 px-4 rounded-lg font-medium transition-colors">
                        Simpan
                    </button>
                    <button type="button" id="cancelEditTeacher" class="flex-1 bg-gray-300 hover:bg-gray-400 text-gray-700 py-2 px-4 rounded-lg font-medium transition-colors">
                        Tutup
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Admin Password Modal -->
    <div id="adminPasswordModal" class="modal">
        <div class="bg-white rounded-xl p-6 max-w-sm w-full mx-4 card-shadow">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-gray-800">🔒 Panel Admin</h3>
                <button id="closePasswordModal" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd"/>
                    </svg>
                </button>
            </div>
            
            <div class="mb-4">
                <p class="text-gray-600 mb-3">Masukkan kata laluan untuk akses panel admin:</p>
                <input type="password" id="adminPassword" placeholder="Kata laluan admin" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-cyan-500 focus:border-cyan-500">
                <div id="passwordError" class="text-red-600 text-sm mt-1 hidden">Kata laluan salah!</div>
            </div>
            
            <div class="flex gap-3">
                <button id="submitPassword" class="flex-1 bg-cyan-600 hover:bg-cyan-700 text-white py-2 px-4 rounded-lg font-medium transition-colors">
                    Masuk
                </button>
                <button id="cancelPassword" class="flex-1 bg-gray-300 hover:bg-gray-400 text-gray-700 py-2 px-4 rounded-lg font-medium transition-colors">
                    Tutup
                </button>
            </div>
        </div>
    </div>

    <!-- Confirmation Modal -->
    <div id="confirmModal" class="modal">
        <div class="bg-white rounded-xl p-6 max-w-md w-full mx-4 card-shadow">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-gray-800">⚠️ Pengesahan</h3>
            </div>
            
            <div id="confirmMessage" class="mb-6 text-gray-700">
                <!-- Confirmation message will be populated -->
            </div>
            
            <div class="flex gap-3">
                <button id="confirmYes" class="flex-1 bg-red-600 hover:bg-red-700 text-white py-2 px-4 rounded-lg font-medium transition-colors">
                    Ya, Padam
                </button>
                <button id="confirmNo" class="flex-1 bg-gray-300 hover:bg-gray-400 text-gray-700 py-2 px-4 rounded-lg font-medium transition-colors">
                    Batal
                </button>
            </div>
        </div>
    </div>

    <!-- Toast Container -->
    <div id="toastContainer"></div>

    <script>
        // Firebase Configuration
        const firebaseConfig = {
            apiKey: "AIzaSyAZr8XXK8XrbffmY24d0jDI-9M2NXZwiqQ",
            authDomain: "etempahan-474d3.firebaseapp.com",
            projectId: "etempahan-474d3",
            storageBucket: "etempahan-474d3.firebasestorage.app",
            messagingSenderId: "351182608465",
            appId: "1:351182608465:web:62b9e6f349aed679748070",
            measurementId: "G-VNKK8L3SP4"
        };

        // Initialize Firebase
        firebase.initializeApp(firebaseConfig);
        const db = firebase.firestore();

        // Google Sheets Configuration - UPDATED WITH YOUR URL
        const GOOGLE_SHEETS_URL = 'https://script.google.com/macros/s/AKfycbxN6eqxPjZ-K_oHdUkTwd95mqbdgkyZ3M5u84riqaN6DWtjWE1QJFcUunKmXFHZJOdcaA/exec';
        
        // Google Sheets Integration Functions
        async function sendToGoogleSheets(bookingData) {
            try {
                console.log('Sending to Google Sheets:', bookingData);
                
                const response = await fetch(GOOGLE_SHEETS_URL, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        action: 'addBooking',
                        data: bookingData
                    })
                });
                
                console.log('Google Sheets response received');
                return true;
            } catch (error) {
                console.error('Error sending to Google Sheets:', error);
                return false;
            }
        }

        async function updateGoogleSheets(bookingData) {
            try {
                console.log('Updating Google Sheets:', bookingData);
                
                const response = await fetch(GOOGLE_SHEETS_URL, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        action: 'updateBooking',
                        data: bookingData
                    })
                });
                
                console.log('Google Sheets update response received');
                return true;
            } catch (error) {
                console.error('Error updating Google Sheets:', error);
                return false;
            }
        }

        async function deleteFromGoogleSheets(bookingId) {
            try {
                console.log('Deleting from Google Sheets:', bookingId);
                
                const response = await fetch(GOOGLE_SHEETS_URL, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        action: 'deleteBooking',
                        bookingId: bookingId
                    })
                });
                
                console.log('Google Sheets delete response received');
                return true;
            } catch (error) {
                console.error('Error deleting from Google Sheets:', error);
                return false;
            }
        }

        // Global variables
        let currentWeek = new Date();
        let currentRoom = '';
        let selectedSlots = [];
        let bookings = [];
        let teachers = [];
        let subjects = [];
        let classes = [];
        let rooms = []; // Stores room data
        let teacherData = []; // Stores detailed teacher info with classes and subjects
        let editingBooking = null;
        let confirmCallback = null;
        let isOnline = navigator.onLine;
        let syncInProgress = false;

        // Time slots configuration
        const timeSlots = [
            '07:40–08:10', '08:10–08:40', '08:40–09:10', '09:10–09:40', '09:40–10:10',
            '10:10–10:30', '10:30–11:00', '11:00–11:30', '11:30–12:00', '12:00–12:30',
            '12:30–01:00', '01:00–01:30'
        ];

        const khamisTimeSlots = [
            '07:20–08:00', '08:00–08:30', '08:30–09:00', '09:00–09:30', '09:30–10:00',
            '10:10–10:30', '10:30–11:00', '11:00–11:30', '11:30–12:00', '', '', ''
        ];

        const jumaatTimeSlots = [
            '07:30–08:00', '08:00–08:30', '08:30–09:00', '09:00–09:30', '09:30–10:00',
            '10:00–10:20', '10:20–10:50', '10:50–11:20', '11:20–11:50', '', '', ''
        ];

        const days = ['ISNIN', 'SELASA', 'RABU', 'KHAMIS', 'JUMAAT'];

        const roomNames = {
            'makmal-komputer': 'Makmal Komputer',
            'bilik-sains': 'Bilik Sains',
            'bilik-bahasa': 'Bilik Bahasa',
            'bilik-akses': 'Bilik Akses'
        };

        // Firebase Sync Functions
        async function syncToFirestore(collection, data, showSuccess = true) {
            if (!isOnline || syncInProgress) return false;
            
            try {
                syncInProgress = true;
                updateConnectionStatus('syncing');
                
                // Clean data to remove undefined values
                const cleanData = data.map(item => {
                    const cleanItem = {};
                    Object.keys(item).forEach(key => {
                        cleanItem[key] = item[key] !== undefined ? item[key] : '';
                    });
                    return cleanItem;
                });
                
                // Clear existing data
                const snapshot = await db.collection(collection).get();
                const batch = db.batch();
                
                snapshot.docs.forEach(doc => {
                    batch.delete(doc.ref);
                });
                
                // Add new clean data
                cleanData.forEach((item, index) => {
                    const docRef = db.collection(collection).doc();
                    batch.set(docRef, { ...item, index });
                });
                
                await batch.commit();
                
                if (showSuccess) {
                    showToast(`Data ${collection} berjaya disync ke Firestore!`);
                }
                updateConnectionStatus('online');
                return true;
            } catch (error) {
                console.error(`Error syncing ${collection}:`, error);
                showToast(`Ralat sync ${collection}: ${error.message}`, 'error');
                updateConnectionStatus('error');
                return false;
            } finally {
                syncInProgress = false;
            }
        }

        // Enhanced sync function with retry mechanism
        async function syncToFirestoreWithRetry(collection, data, maxRetries = 2) {
            if (!isOnline) return false;
            
            for (let attempt = 1; attempt <= maxRetries; attempt++) {
                try {
                    console.log(`Syncing ${collection} - attempt ${attempt}/${maxRetries}`);
                    
                    // Clean data to remove undefined values
                    const cleanData = data.map(item => {
                        const cleanItem = {};
                        Object.keys(item).forEach(key => {
                            cleanItem[key] = item[key] !== undefined ? item[key] : '';
                        });
                        return cleanItem;
                    });
                    
                    // Clear existing data first
                    const snapshot = await db.collection(collection).get();
                    const deleteBatch = db.batch();
                    
                    snapshot.docs.forEach(doc => {
                        deleteBatch.delete(doc.ref);
                    });
                    
                    if (snapshot.docs.length > 0) {
                        await deleteBatch.commit();
                        console.log(`Cleared ${snapshot.docs.length} existing documents from ${collection}`);
                    }
                    
                    // Add new data in smaller batches to avoid limits
                    const batchSize = 100; // Firestore batch limit is 500, using 100 for safety
                    
                    for (let i = 0; i < cleanData.length; i += batchSize) {
                        const batch = db.batch();
                        const batchData = cleanData.slice(i, i + batchSize);
                        
                        batchData.forEach((item, batchIndex) => {
                            const docRef = db.collection(collection).doc();
                            const docData = {
                                ...item,
                                index: i + batchIndex,
                                syncedAt: new Date().toISOString()
                            };
                            batch.set(docRef, docData);
                        });
                        
                        await batch.commit();
                        console.log(`Synced batch ${Math.floor(i/batchSize) + 1} for ${collection} (${batchData.length} items)`);
                    }
                    
                    console.log(`Successfully synced ${cleanData.length} items to ${collection}`);
                    return true;
                    
                } catch (error) {
                    console.error(`Attempt ${attempt} failed for ${collection}:`, error);
                    
                    if (attempt === maxRetries) {
                        console.error(`All ${maxRetries} attempts failed for ${collection}`);
                        return false;
                    }
                    
                    // Wait before retry (exponential backoff)
                    const delay = Math.pow(2, attempt) * 1000;
                    console.log(`Waiting ${delay}ms before retry...`);
                    await new Promise(resolve => setTimeout(resolve, delay));
                }
            }
            
            return false;
        }

        async function loadFromFirestore(collection) {
            if (!isOnline) return null;
            
            try {
                updateConnectionStatus('loading');
                const snapshot = await db.collection(collection).orderBy('index').get();
                const data = [];
                
                snapshot.forEach(doc => {
                    const item = doc.data();
                    delete item.index; // Remove index field
                    data.push(item);
                });
                
                updateConnectionStatus('online');
                return data;
            } catch (error) {
                console.error(`Error loading ${collection}:`, error);
                updateConnectionStatus('error');
                return null;
            }
        }

        async function syncAllData() {
            if (!isOnline || syncInProgress) return;
            
            try {
                syncInProgress = true;
                updateConnectionStatus('syncing');
                
                // Prepare clean data for all collections
                const cleanBookings = bookings.map(booking => {
                    const cleanBooking = {};
                    Object.keys(booking).forEach(key => {
                        cleanBooking[key] = booking[key] !== undefined ? booking[key] : '';
                    });
                    return cleanBooking;
                });
                
                // Sync all collections with clean data
                const results = await Promise.allSettled([
                    syncToFirestoreWithRetry('bookings', cleanBookings),
                    syncToFirestoreWithRetry('teachers', teachers.map(name => ({ name: name || '' }))),
                    syncToFirestoreWithRetry('subjects', subjects.map(name => ({ name: name || '' }))),
                    syncToFirestoreWithRetry('classes', classes.map(cls => ({ 
                        name: cls.name || '', 
                        year: cls.year || 1 
                    }))),
                    syncToFirestoreWithRetry('rooms', rooms.map(room => ({ 
                        id: room.id || '', 
                        name: room.name || '' 
                    }))),
                    syncToFirestoreWithRetry('teacherData', teacherData.map(teacher => ({
                        name: teacher.name || '',
                        classes: teacher.classes || [],
                        subjects: teacher.subjects || []
                    })))
                ]);
                
                const successCount = results.filter(result => result.status === 'fulfilled' && result.value).length;
                const totalCount = results.length;
                
                if (successCount === totalCount) {
                    showToast('✅ Semua data berjaya disync ke Firestore!');
                    updateConnectionStatus('online');
                } else {
                    showToast(`⚠️ ${successCount}/${totalCount} koleksi berjaya disync`, 'warning');
                    updateConnectionStatus('error');
                }
            } catch (error) {
                console.error('Error syncing all data:', error);
                showToast('Ralat sync data: ' + error.message, 'error');
                updateConnectionStatus('error');
            } finally {
                syncInProgress = false;
            }
        }

        async function loadAllData() {
            if (!isOnline) {
                loadLocalData();
                return;
            }
            
            try {
                updateConnectionStatus('loading');
                
                // Load data from Firestore
                const [firestoreBookings, firestoreTeachers, firestoreSubjects, firestoreClasses, firestoreRooms, firestoreTeacherData] = await Promise.all([
                    loadFromFirestore('bookings'),
                    loadFromFirestore('teachers'),
                    loadFromFirestore('subjects'),
                    loadFromFirestore('classes'),
                    loadFromFirestore('rooms'),
                    loadFromFirestore('teacherData')
                ]);
                
                // Use Firestore data if available, otherwise use local/default data
                if (firestoreBookings !== null) {
                    bookings = firestoreBookings;
                    localStorage.setItem('bookings', JSON.stringify(bookings));
                } else {
                    bookings = JSON.parse(localStorage.getItem('bookings') || '[]');
                }
                
                if (firestoreTeachers !== null) {
                    // Remove duplicates and filter out empty names
                    const uniqueTeachers = [...new Set(firestoreTeachers.map(t => t.name).filter(name => name && name.trim()))];
                    teachers = uniqueTeachers;
                    localStorage.setItem('teachers', JSON.stringify(teachers));
                } else {
                    teachers = JSON.parse(localStorage.getItem('teachers') || '["Cikgu Ahmad", "Cikgu Siti", "Cikgu Rahman", "Cikgu Fatimah"]');
                }
                
                if (firestoreSubjects !== null) {
                    // Remove duplicates and filter out empty names
                    const uniqueSubjects = [...new Set(firestoreSubjects.map(s => s.name).filter(name => name && name.trim()))];
                    subjects = uniqueSubjects;
                    localStorage.setItem('subjects', JSON.stringify(subjects));
                } else {
                    subjects = JSON.parse(localStorage.getItem('subjects') || '["Bahasa Melayu", "Matematik", "Sains", "Bahasa Inggeris", "Sejarah"]');
                }
                
                if (firestoreClasses !== null) {
                    // Remove duplicates based on class name
                    const uniqueClasses = firestoreClasses.filter((cls, index, self) => 
                        cls.name && cls.name.trim() && 
                        index === self.findIndex(c => c.name === cls.name)
                    );
                    classes = uniqueClasses;
                    localStorage.setItem('classes', JSON.stringify(classes));
                } else {
                    classes = JSON.parse(localStorage.getItem('classes') || '[{"name":"1 Cempaka","year":1},{"name":"1 Mawar","year":1},{"name":"2 Cempaka","year":2},{"name":"2 Mawar","year":2},{"name":"3 Cempaka","year":3},{"name":"3 Mawar","year":3},{"name":"4 Cempaka","year":4},{"name":"4 Mawar","year":4},{"name":"5 Cempaka","year":5},{"name":"5 Mawar","year":5},{"name":"6 Cempaka","year":6},{"name":"6 Mawar","year":6}]');
                }
                
                if (firestoreRooms !== null) {
                    // Remove duplicates based on room id
                    const uniqueRooms = firestoreRooms.filter((room, index, self) => 
                        room.id && room.id.trim() && 
                        index === self.findIndex(r => r.id === room.id)
                    );
                    rooms = uniqueRooms;
                    localStorage.setItem('rooms', JSON.stringify(rooms));
                } else {
                    rooms = JSON.parse(localStorage.getItem('rooms') || '[{"id":"makmal-komputer","name":"Makmal Komputer"},{"id":"bilik-sains","name":"Bilik Sains"},{"id":"bilik-bahasa","name":"Bilik Bahasa"},{"id":"bilik-akses","name":"Bilik Akses"}]');
                }
                
                if (firestoreTeacherData !== null) {
                    // Remove duplicates based on teacher name
                    const uniqueTeacherData = firestoreTeacherData.filter((teacher, index, self) => 
                        teacher.name && teacher.name.trim() && 
                        index === self.findIndex(t => t.name === teacher.name)
                    );
                    teacherData = uniqueTeacherData;
                    localStorage.setItem('teacherData', JSON.stringify(teacherData));
                } else {
                    teacherData = JSON.parse(localStorage.getItem('teacherData') || '[]');
                }
                
                updateConnectionStatus('online');
                showToast('Data berjaya dimuat dari Firestore!');
            } catch (error) {
                console.error('Error loading from Firestore:', error);
                loadLocalData();
                updateConnectionStatus('error');
                showToast('Menggunakan data tempatan', 'warning');
            }
            
            populateDropdowns();
            populateRoomSelector();
            populateBookingHistory();
        }

        function loadLocalData() {
            bookings = JSON.parse(localStorage.getItem('bookings') || '[]');
            teachers = JSON.parse(localStorage.getItem('teachers') || '["Cikgu Ahmad", "Cikgu Siti", "Cikgu Rahman", "Cikgu Fatimah"]');
            subjects = JSON.parse(localStorage.getItem('subjects') || '["Bahasa Melayu", "Matematik", "Sains", "Bahasa Inggeris", "Sejarah"]');
            classes = JSON.parse(localStorage.getItem('classes') || '[{"name":"1 Cempaka","year":1},{"name":"1 Mawar","year":1},{"name":"2 Cempaka","year":2},{"name":"2 Mawar","year":2},{"name":"3 Cempaka","year":3},{"name":"3 Mawar","year":3},{"name":"4 Cempaka","year":4},{"name":"4 Mawar","year":4},{"name":"5 Cempaka","year":5},{"name":"5 Mawar","year":5},{"name":"6 Cempaka","year":6},{"name":"6 Mawar","year":6}]');
            rooms = JSON.parse(localStorage.getItem('rooms') || '[{"id":"makmal-komputer","name":"Makmal Komputer"},{"id":"bilik-sains","name":"Bilik Sains"},{"id":"bilik-bahasa","name":"Bilik Bahasa"},{"id":"bilik-akses","name":"Bilik Akses"}]');
            teacherData = JSON.parse(localStorage.getItem('teacherData') || '[]');
        }

        function updateConnectionStatus(status) {
            const indicator = document.getElementById('statusIndicator');
            const text = document.getElementById('statusText');
            
            switch (status) {
                case 'online':
                    indicator.className = 'w-3 h-3 rounded-full bg-green-400';
                    text.textContent = 'Firestore + Sheets';
                    break;
                case 'offline':
                    indicator.className = 'w-3 h-3 rounded-full bg-gray-400';
                    text.textContent = 'LocalStorage (Offline)';
                    break;
                case 'syncing':
                    indicator.className = 'w-3 h-3 rounded-full bg-blue-400 animate-pulse';
                    text.textContent = 'Syncing...';
                    break;
                case 'loading':
                    indicator.className = 'w-3 h-3 rounded-full bg-yellow-400 animate-pulse';
                    text.textContent = 'Loading...';
                    break;
                case 'error':
                    indicator.className = 'w-3 h-3 rounded-full bg-red-400';
                    text.textContent = 'Connection Error';
                    break;
            }
        }

        // Initialize default data
        function initializeDefaultData() {
            loadAllData();
        }

        // Utility functions
        function showToast(message, type = 'success') {
            const toast = document.createElement('div');
            let bgColor = 'bg-green-500';
            
            if (type === 'error') {
                bgColor = 'bg-red-500';
            } else if (type === 'info') {
                bgColor = 'bg-blue-500';
            } else if (type === 'warning') {
                bgColor = 'bg-yellow-500';
            }
            
            toast.className = `toast ${bgColor} text-white px-6 py-3 rounded-lg shadow-lg`;
            toast.textContent = message;
            
            document.getElementById('toastContainer').appendChild(toast);
            
            setTimeout(() => toast.classList.add('show'), 100);
            setTimeout(() => {
                toast.classList.remove('show');
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function getWeekStart(date) {
            const d = new Date(date);
            const day = d.getDay();
            const diff = d.getDate() - day + (day === 0 ? -6 : 1);
            return new Date(d.setDate(diff));
        }

        function formatDate(date) {
            return date.toLocaleDateString('ms-MY', { 
                day: '2-digit', 
                month: '2-digit', 
                year: 'numeric' 
            });
        }

        function getDateKey(date) {
            return date.toISOString().split('T')[0];
        }

        function populateRoomSelector() {
            const roomSelector = document.getElementById('roomSelector');
            const currentValue = roomSelector.value;
            
            // Clear existing options
            roomSelector.innerHTML = '';
            
            // Add empty option first
            const emptyOption = document.createElement('option');
            emptyOption.value = '';
            emptyOption.textContent = 'Pilih Bilik Khas';
            roomSelector.appendChild(emptyOption);
            
            // Add room options (avoid duplicates)
            const addedRooms = new Set();
            rooms.forEach(room => {
                if (!addedRooms.has(room.id)) {
                    const option = document.createElement('option');
                    option.value = room.id;
                    option.textContent = room.name;
                    roomSelector.appendChild(option);
                    addedRooms.add(room.id);
                }
            });
            
            // Restore previous selection or leave empty
            if (currentValue && rooms.some(r => r.id === currentValue)) {
                roomSelector.value = currentValue;
                currentRoom = currentValue;
            } else {
                roomSelector.value = '';
                currentRoom = '';
            }
        }

        function filterSubjectsAndClasses(teacherName, subjectSelectId, classSelectId) {
            const teacherInfo = teacherData.find(t => t.name === teacherName);
            
            // Filter subjects
            const subjectSelect = document.getElementById(subjectSelectId);
            const currentSubject = subjectSelect.value;
            subjectSelect.innerHTML = '<option value="">Pilih Mata Pelajaran</option>';
            
            if (teacherInfo && teacherInfo.subjects && teacherInfo.subjects.length > 0) {
                teacherInfo.subjects.forEach(subject => {
                    const option = document.createElement('option');
                    option.value = subject;
                    option.textContent = subject;
                    if (subject === currentSubject) option.selected = true;
                    subjectSelect.appendChild(option);
                });
            } else {
                // If no teacher data, show all subjects
                subjects.forEach(subject => {
                    const option = document.createElement('option');
                    option.value = subject;
                    option.textContent = subject;
                    if (subject === currentSubject) option.selected = true;
                    subjectSelect.appendChild(option);
                });
            }
            
            // Filter classes
            const classSelect = document.getElementById(classSelectId);
            const currentClass = classSelect.value;
            classSelect.innerHTML = '<option value="">Pilih Kelas</option>';
            
            if (teacherInfo && teacherInfo.classes && teacherInfo.classes.length > 0) {
                teacherInfo.classes.forEach(className => {
                    const option = document.createElement('option');
                    option.value = className;
                    option.textContent = className;
                    if (className === currentClass) option.selected = true;
                    classSelect.appendChild(option);
                });
            } else {
                // If no teacher data, show all classes
                classes.forEach(cls => {
                    const option = document.createElement('option');
                    option.value = cls.name;
                    option.textContent = cls.name;
                    if (cls.name === currentClass) option.selected = true;
                    classSelect.appendChild(option);
                });
            }
        }

        function populateDropdowns() {
            // Populate teachers (avoid duplicates)
            const teacherSelects = ['teacherName'];
            teacherSelects.forEach(selectId => {
                const select = document.getElementById(selectId);
                const currentValue = select.value;
                select.innerHTML = '<option value="">Pilih Guru</option>';
                
                const addedTeachers = new Set();
                teachers.forEach(teacher => {
                    if (teacher && !addedTeachers.has(teacher)) {
                        const option = document.createElement('option');
                        option.value = teacher;
                        option.textContent = teacher;
                        select.appendChild(option);
                        addedTeachers.add(teacher);
                    }
                });
                
                // Restore selection if still valid
                if (currentValue && teachers.includes(currentValue)) {
                    select.value = currentValue;
                }
            });

            // Populate subjects - will be filtered based on teacher selection
            const subjectSelects = ['subject', 'editSubject'];
            subjectSelects.forEach(selectId => {
                const select = document.getElementById(selectId);
                const currentValue = select.value;
                select.innerHTML = '<option value="">Pilih Mata Pelajaran</option>';
                
                const addedSubjects = new Set();
                subjects.forEach(subject => {
                    if (subject && !addedSubjects.has(subject)) {
                        const option = document.createElement('option');
                        option.value = subject;
                        option.textContent = subject;
                        select.appendChild(option);
                        addedSubjects.add(subject);
                    }
                });
                
                // Restore selection if still valid
                if (currentValue && subjects.includes(currentValue)) {
                    select.value = currentValue;
                }
            });

            // Populate classes - will be filtered based on teacher selection
            const classSelects = ['className', 'editClassName'];
            classSelects.forEach(selectId => {
                const select = document.getElementById(selectId);
                const currentValue = select.value;
                select.innerHTML = '<option value="">Pilih Kelas</option>';
                
                const addedClasses = new Set();
                classes.forEach(cls => {
                    if (cls.name && !addedClasses.has(cls.name)) {
                        const option = document.createElement('option');
                        option.value = cls.name;
                        option.textContent = cls.name;
                        select.appendChild(option);
                        addedClasses.add(cls.name);
                    }
                });
                
                // Restore selection if still valid
                if (currentValue && classes.some(c => c.name === currentValue)) {
                    select.value = currentValue;
                }
            });
        }

        function updateWeekDisplay() {
            const weekStart = getWeekStart(currentWeek);
            const weekEnd = new Date(weekStart);
            weekEnd.setDate(weekEnd.getDate() + 4);
            
            document.getElementById('weekDisplay').textContent = 
                `${formatDate(weekStart)} - ${formatDate(weekEnd)}`;
        }

        function generateTimetableGrid() {
            const container = document.getElementById('timetableContainer');
            container.innerHTML = '';

            // Check if room is selected
            if (!currentRoom) {
                container.innerHTML = `
                    <div class="col-span-full flex flex-col items-center justify-center py-16 text-center">
                        <div class="text-6xl mb-4">🏫</div>
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Pilih Bilik Dahulu</h3>
                        <p class="text-gray-600 mb-4">Sila pilih bilik khas dari dropdown di atas untuk melihat jadual tempahan.</p>
                        <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 max-w-md">
                            <p class="text-sm text-blue-700">
                                💡 <strong>Tip:</strong> Gunakan dropdown "Pilih Bilik" di bahagian atas untuk memilih bilik yang ingin anda tempah.
                            </p>
                        </div>
                    </div>
                `;
                return;
            }

            const weekStart = getWeekStart(currentWeek);
            
            // Header corner cell
            const cornerCell = document.createElement('div');
            cornerCell.className = 'grid-cell diagonal-header';
            cornerCell.innerHTML = `
                <span class="diagonal-text-top">WAKTU</span>
                <span class="diagonal-text-bottom">HARI</span>
            `;
            container.appendChild(cornerCell);

            // Time header cells
            timeSlots.forEach(slot => {
                const timeCell = document.createElement('div');
                timeCell.className = 'grid-cell time-header';
                
                if (slot === '10:10–10:30') {
                    timeCell.innerHTML = '<div class="rehat-vertical">REHAT</div>';
                } else {
                    timeCell.textContent = slot;
                }
                container.appendChild(timeCell);
            });

            // Day rows
            days.forEach((day, dayIndex) => {
                // Day header cell
                const dayCell = document.createElement('div');
                dayCell.className = 'grid-cell day-header';
                
                const dayDate = new Date(weekStart);
                dayDate.setDate(dayDate.getDate() + dayIndex);
                
                dayCell.innerHTML = `
                    <div class="text-center">
                        <div class="font-bold">${day}</div>
                        <div class="text-xs opacity-90">${dayDate.getDate()}/${dayDate.getMonth() + 1}</div>
                    </div>
                `;
                container.appendChild(dayCell);

                // Time slot cells
                timeSlots.forEach((slot, slotIndex) => {
                    const slotCell = document.createElement('div');
                    slotCell.className = 'grid-cell';
                    
                    const slotDate = new Date(weekStart);
                    slotDate.setDate(slotDate.getDate() + dayIndex);
                    
                    let actualSlot = slot;
                    let isBookable = true;
                    
                    if (day === 'KHAMIS') {
                        actualSlot = khamisTimeSlots[slotIndex];
                        if (!actualSlot) {
                            actualSlot = timeSlots[slotIndex];
                        }
                    } else if (day === 'JUMAAT') {
                        actualSlot = jumaatTimeSlots[slotIndex];
                        
                        if (slotIndex === 5) {
                            slotCell.className += ' slot-non-bookable rehat-vertical';
                            slotCell.textContent = 'REHAT';
                            isBookable = false;
                        } else if (!actualSlot) {
                            actualSlot = timeSlots[slotIndex];
                        }
                    }
                    
                    if (day !== 'JUMAAT' && slot === '10:10–10:30') {
                        slotCell.className += ' slot-non-bookable rehat-vertical';
                        slotCell.textContent = 'REHAT';
                        isBookable = false;
                    }
                    
                    if (isBookable && actualSlot) {
                        const slotKey = `${getDateKey(slotDate)}-${currentRoom}-${dayIndex}-${slotIndex}`;
                        const booking = bookings.find(b => b.id === slotKey);
                        
                        if (booking) {
                            slotCell.className += ' slot-booked';
                            slotCell.innerHTML = `
                                <div class="text-center">
                                    <div class="font-semibold text-xs">${booking.teacherName}</div>
                                    <div class="text-xs">${booking.subject}</div>
                                    <div class="text-xs">${booking.className}</div>
                                </div>
                            `;
                            slotCell.title = `${booking.teacherName}\n${booking.subject}\n${booking.className}\n${actualSlot}`;
                            slotCell.addEventListener('click', () => openEditModal(booking));
                        } else {
                            slotCell.className += ' slot-free';
                            slotCell.innerHTML = `
                                <div class="text-center">
                                    <div class="text-gray-400 text-xs">Kosong</div>
                                </div>
                            `;
                            slotCell.title = `Slot Kosong - ${actualSlot}`;
                            slotCell.addEventListener('click', (e) => handleSlotClick(e, dayIndex, slotIndex, actualSlot));
                        }
                    }
                    
                    container.appendChild(slotCell);
                });
            });

            // Friday timing row
            const fridayCell = document.createElement('div');
            fridayCell.className = 'grid-cell day-header';
            fridayCell.innerHTML = `
                <div class="text-center">
                    <div class="font-bold text-yellow-300">WAKTU JUMAAT</div>
                    <div class="text-xs opacity-90">Jadual Khas</div>
                </div>
            `;
            container.appendChild(fridayCell);

            jumaatTimeSlots.forEach((slot, slotIndex) => {
                const timeCell = document.createElement('div');
                timeCell.className = 'grid-cell';
                
                if (slotIndex === 5) {
                    timeCell.className += ' slot-non-bookable rehat-vertical';
                    timeCell.style.background = 'linear-gradient(135deg, #fef3c7, #fde68a)';
                    timeCell.innerHTML = '<div class="rehat-vertical text-yellow-800">REHAT</div>';
                } else if (!slot) {
                    timeCell.className += ' slot-non-bookable';
                    timeCell.style.background = 'linear-gradient(135deg, #f3f4f6, #e5e7eb)';
                    timeCell.innerHTML = '<div class="text-gray-400 text-xs">-</div>';
                } else {
                    timeCell.className += ' time-header';
                    timeCell.style.background = 'linear-gradient(135deg, #fbbf24, #f59e0b)';
                    timeCell.textContent = slot;
                }
                container.appendChild(timeCell);
            });
            

        }

        function handleSlotClick(e, dayIndex, slotIndex, timeSlot) {
            const existingIndex = selectedSlots.findIndex(slot => 
                slot.dayIndex === dayIndex && slot.slotIndex === slotIndex
            );
            
            if (existingIndex !== -1) {
                selectedSlots.splice(existingIndex, 1);
            } else {
                selectedSlots.push({ dayIndex, slotIndex, timeSlot });
            }
            
            updateSlotSelection();
            updateSelectedSlotsDisplay();
        }

        function updateSlotSelection() {
            const cells = document.querySelectorAll('.grid-cell');
            cells.forEach(cell => cell.classList.remove('slot-selected'));
            
            selectedSlots.forEach(slot => {
                const cellIndex = 1 + timeSlots.length + (slot.dayIndex * (timeSlots.length + 1)) + slot.slotIndex + 1;
                const cell = cells[cellIndex];
                if (cell) {
                    cell.classList.add('slot-selected');
                }
            });
        }

        function updateSelectedSlotsDisplay() {
            const container = document.getElementById('selectedSlotsInfo');
            const listContainer = document.getElementById('selectedSlotsList');
            
            if (selectedSlots.length === 0) {
                container.classList.add('hidden');
                return;
            }
            
            container.classList.remove('hidden');
            
            const weekStart = getWeekStart(currentWeek);
            const slotsByDay = {};
            
            selectedSlots.forEach(slot => {
                const dayName = days[slot.dayIndex];
                if (!slotsByDay[dayName]) {
                    slotsByDay[dayName] = [];
                }
                slotsByDay[dayName].push(slot);
            });
            
            let listHTML = '';
            
            Object.keys(slotsByDay).forEach(dayName => {
                const daySlots = slotsByDay[dayName];
                const dayIndex = daySlots[0].dayIndex;
                const slotDate = new Date(weekStart);
                slotDate.setDate(slotDate.getDate() + dayIndex);
                
                daySlots.sort((a, b) => a.slotIndex - b.slotIndex);
                
                const startTime = daySlots[0].timeSlot.split('–')[0];
                const endTime = daySlots[daySlots.length - 1].timeSlot.split('–')[1];
                
                listHTML += `
                    <div class="bg-yellow-50 border border-yellow-200 rounded-lg p-4">
                        <div class="font-medium text-yellow-800">📅 ${dayName}</div>
                        <div class="text-sm text-yellow-700">${formatDate(slotDate)}</div>
                        <div class="text-sm text-yellow-700">🕐 ${startTime} - ${endTime}</div>
                        <div class="text-xs text-yellow-600 mt-1">${daySlots.length} slot dipilih</div>
                    </div>
                `;
            });
            
            listContainer.innerHTML = listHTML;
        }

        function updateBookingModalInfo() {
            if (selectedSlots.length === 0) return;
            
            const weekStart = getWeekStart(currentWeek);
            const slotsByDay = {};
            
            selectedSlots.forEach(slot => {
                const dayName = days[slot.dayIndex];
                if (!slotsByDay[dayName]) {
                    slotsByDay[dayName] = [];
                }
                slotsByDay[dayName].push(slot);
            });
            
            let infoHTML = '';
            
            Object.keys(slotsByDay).forEach(dayName => {
                const daySlots = slotsByDay[dayName];
                const dayIndex = daySlots[0].dayIndex;
                const slotDate = new Date(weekStart);
                slotDate.setDate(slotDate.getDate() + dayIndex);
                
                daySlots.sort((a, b) => a.slotIndex - b.slotIndex);
                
                const startTime = daySlots[0].timeSlot.split('–')[0];
                const endTime = daySlots[daySlots.length - 1].timeSlot.split('–')[1];
                
                infoHTML += `
                    <div class="mb-2">
                        <div class="font-medium">📅 ${dayName}, ${formatDate(slotDate)}</div>
                        <div class="text-sm">🕐 ${startTime} - ${endTime} (${daySlots.length} slot)</div>
                    </div>
                `;
            });
            
            infoHTML += `
                <div class="text-sm mt-2 pt-2 border-t">
                    <div>🏫 ${rooms.find(r => r.id === currentRoom)?.name || currentRoom}</div>
                    <div>📊 Jumlah: ${selectedSlots.length} slot dipilih</div>
                </div>
            `;
            
            document.getElementById('bookingSlotInfo').innerHTML = infoHTML;
        }

        function openBookingModal() {
            if (selectedSlots.length === 0) return;
            
            updateBookingModalInfo();
            document.getElementById('bookingModal').classList.add('show');
        }

        function openEditModal(booking) {
            editingBooking = booking;
            
            const weekStart = getWeekStart(currentWeek);
            const slotDate = new Date(weekStart);
            slotDate.setDate(slotDate.getDate() + booking.dayIndex);
            
            document.getElementById('editSlotInfo').innerHTML = `
                <div class="font-medium">📅 ${days[booking.dayIndex]}, ${formatDate(slotDate)}</div>
                <div class="text-sm">🕐 ${booking.slotLabel}</div>
                <div class="text-sm">🏫 ${rooms.find(r => r.id === currentRoom)?.name || currentRoom}</div>
                <div class="text-sm">👨‍🏫 ${booking.teacherName}</div>
            `;
            
            document.getElementById('editSubject').value = booking.subject;
            document.getElementById('editClassName').value = booking.className;
            document.getElementById('editNotes').value = booking.notes || '';
            
            document.getElementById('editBookingModal').classList.add('show');
        }

        function openEditModal(booking) {
            editingBooking = booking;
            
            const slotDate = new Date(booking.date);
            
            document.getElementById('editSlotInfo').innerHTML = `
                <div class="font-medium">📅 ${days[booking.dayIndex]}, ${formatDate(slotDate)}</div>
                <div class="text-sm">🕐 ${booking.slotLabel}</div>
                <div class="text-sm">🏫 ${booking.roomName || rooms.find(r => r.id === booking.roomId)?.name || booking.roomId}</div>
                <div class="text-sm">👨‍🏫 ${booking.teacherName}</div>
            `;
            
            document.getElementById('editSubject').value = booking.subject;
            document.getElementById('editClassName').value = booking.className;
            document.getElementById('editNotes').value = booking.notes || '';
            
            document.getElementById('editBookingModal').classList.add('show');
        }

        function openEditModalFromHistory(bookingId, event) {
            event.stopPropagation();
            const booking = bookings.find(b => b.id === bookingId);
            if (!booking) {
                showToast('Tempahan tidak dijumpai!', 'error');
                return;
            }
            // Ensure currentRoom is set correctly before opening edit modal
            // although the updated openEditModal does not depend on it.
            if (document.getElementById('roomSelector').value !== booking.roomId) {
                document.getElementById('roomSelector').value = booking.roomId;
                currentRoom = booking.roomId;
            }
            openEditModal(booking);
        }

        function rebookSlot(bookingId, event) {
            event.stopPropagation();
            const originalBooking = bookings.find(b => b.id === bookingId);
            if (!originalBooking) {
                showToast('Tempahan asal tidak dijumpai!', 'error');
                return;
            }

            // Close admin modal if open
            document.getElementById('adminModal').classList.remove('show');
            
            // Go to the current week
            currentWeek = new Date();
            
            // Set room to the original booking's room
            if (currentRoom !== originalBooking.roomId) {
                currentRoom = originalBooking.roomId;
                document.getElementById('roomSelector').value = currentRoom;
            }

            updateWeekDisplay();
            generateTimetableGrid();

            const weekStart = getWeekStart(currentWeek);
            const targetDate = new Date(weekStart);
            targetDate.setDate(targetDate.getDate() + originalBooking.dayIndex);

            const newSlotKey = `${getDateKey(targetDate)}-${currentRoom}-${originalBooking.dayIndex}-${originalBooking.slotIndex}`;

            const isAlreadyBooked = bookings.find(b => b.id === newSlotKey);
            if (isAlreadyBooked) {
                showToast(`Slot ini (${days[originalBooking.dayIndex]}) pada minggu ini sudah ditempah!`, 'error');
                return;
            }

            selectedSlots = [{
                dayIndex: originalBooking.dayIndex,
                slotIndex: originalBooking.slotIndex,
                timeSlot: originalBooking.slotLabel || (timeSlots[originalBooking.slotIndex] || '')
            }];

            updateSlotSelection();
            updateSelectedSlotsDisplay();
            openBookingModal();

            // Prefill the booking modal
            document.getElementById('teacherName').value = originalBooking.teacherName;
            
            // Trigger change to populate dependent dropdowns
            const teacherChangeEvent = new Event('change');
            document.getElementById('teacherName').dispatchEvent(teacherChangeEvent);

            setTimeout(() => {
                document.getElementById('subject').value = originalBooking.subject;
                document.getElementById('className').value = originalBooking.className;
                document.getElementById('notes').value = originalBooking.notes || '';
            }, 100);

            showToast('Slot telah dipilih. Sila sahkan butiran dan tempah.', 'info');
            document.getElementById('selectedSlotsInfo').scrollIntoView({ behavior: 'smooth' });
        }

        function navigateToBooking(bookingId) {
            const booking = bookings.find(b => b.id === bookingId);
            if (!booking) {
                showToast('Tempahan tidak dijumpai!', 'error');
                return;
            }

            document.getElementById('adminModal').classList.remove('show');

            currentWeek = new Date(booking.date);

            if (currentRoom !== booking.roomId) {
                currentRoom = booking.roomId;
                document.getElementById('roomSelector').value = currentRoom;
            }

            updateWeekDisplay();
            generateTimetableGrid();
            
            document.getElementById('timetableContainer').scrollIntoView({ behavior: 'smooth', block: 'center' });

            showToast(`Menavigasi ke minggu tempahan untuk ${booking.teacherName}.`, 'info');
            
            setTimeout(() => {
                const cells = document.querySelectorAll('.grid-cell');
                const cellIndex = 1 + timeSlots.length + (booking.dayIndex * (timeSlots.length + 1)) + booking.slotIndex + 1;
                const cell = cells[cellIndex];
                if (cell) {
                    cell.style.transition = 'all 0.3s ease';
                    cell.style.transform = 'scale(1.05)';
                    cell.style.boxShadow = '0 0 0 4px rgba(6, 182, 212, 0.5)';
                    
                    setTimeout(() => {
                        cell.style.transform = '';
                        cell.style.boxShadow = '';
                    }, 2500);
                }
            }, 300);
        }

        async function saveBooking(formData) {
            const weekStart = getWeekStart(currentWeek);
            
            // Check for conflicts
            for (const slot of selectedSlots) {
                const slotDate = new Date(weekStart);
                slotDate.setDate(slotDate.getDate() + slot.dayIndex);
                const slotKey = `${getDateKey(slotDate)}-${currentRoom}-${slot.dayIndex}-${slot.slotIndex}`;
                
                if (bookings.some(b => b.id === slotKey)) {
                    showToast('Slot sudah ditempah!', 'error');
                    return;
                }
            }
            
            // Get current room info
            const currentRoomInfo = rooms.find(r => r.id === currentRoom);
            const roomName = currentRoomInfo ? currentRoomInfo.name : (roomNames[currentRoom] || currentRoom);
            
            // Create bookings
            const newBookings = [];
            for (const slot of selectedSlots) {
                const slotDate = new Date(weekStart);
                slotDate.setDate(slotDate.getDate() + slot.dayIndex);
                
                const bookingId = `${getDateKey(slotDate)}-${currentRoom}-${slot.dayIndex}-${slot.slotIndex}`;
                
                // Ensure all fields have valid values (no undefined)
                const booking = {
                    id: bookingId,
                    roomId: currentRoom || '',
                    roomName: roomName || '',
                    date: getDateKey(slotDate),
                    dayIndex: slot.dayIndex,
                    slotIndex: slot.slotIndex,
                    dayName: days[slot.dayIndex] || '',
                    slotLabel: slot.timeSlot || '',
                    start: slot.timeSlot ? slot.timeSlot.split('–')[0] : '',
                    end: slot.timeSlot ? slot.timeSlot.split('–')[1] : '',
                    teacherName: formData.teacherName || '',
                    subject: formData.subject || '',
                    className: formData.className || '',
                    notes: formData.notes || '',
                    createdAt: new Date().toISOString(),
                    formattedDate: slotDate.toLocaleDateString('ms-MY', { 
                        weekday: 'long',
                        day: '2-digit', 
                        month: '2-digit', 
                        year: 'numeric' 
                    })
                };
                
                bookings.push(booking);
                newBookings.push(booking);
            }
            
            // Save to localStorage first
            localStorage.setItem('bookings', JSON.stringify(bookings));
            
            // Send to Google Sheets
            let sheetsSuccess = true;
            try {
                for (const booking of newBookings) {
                    const success = await sendToGoogleSheets(booking);
                    if (!success) sheetsSuccess = false;
                }
                
                if (sheetsSuccess) {
                    showToast('✅ Tempahan berjaya disimpan ke semua platform!');
                } else {
                    showToast('⚠️ Tempahan disimpan tetapi ada masalah dengan Google Sheets', 'warning');
                }
            } catch (error) {
                console.error('Google Sheets error:', error);
                showToast('⚠️ Tempahan disimpan tetapi gagal dihantar ke Google Sheets', 'warning');
            }
            
            // Sync to Firestore if online with clean data
            if (isOnline) {
                try {
                    // Clean bookings data before syncing to ensure no undefined values
                    const cleanBookings = bookings.map(booking => {
                        const cleanBooking = {};
                        Object.keys(booking).forEach(key => {
                            cleanBooking[key] = booking[key] !== undefined ? booking[key] : '';
                        });
                        return cleanBooking;
                    });
                    
                    await syncToFirestoreWithRetry('bookings', cleanBookings);
                } catch (error) {
                    console.error('Firestore sync error:', error);
                    showToast('⚠️ Tempahan disimpan tetapi ada masalah dengan Firestore', 'warning');
                }
            }
            
            selectedSlots = [];
            generateTimetableGrid();
            populateBookingHistory();
        }

        async function updateBooking(formData) {
            const index = bookings.findIndex(b => b.id === editingBooking.id);
            if (index !== -1) {
                // Ensure all fields have valid values
                bookings[index] = {
                    ...bookings[index],
                    subject: formData.subject || '',
                    className: formData.className || '',
                    notes: formData.notes || '',
                    updatedAt: new Date().toISOString()
                };
                
                localStorage.setItem('bookings', JSON.stringify(bookings));
                
                // Update Google Sheets
                try {
                    const success = await updateGoogleSheets(bookings[index]);
                    if (success) {
                        showToast('✅ Tempahan dikemas kini di semua platform!');
                    } else {
                        showToast('⚠️ Tempahan dikemas kini tetapi ada masalah dengan Google Sheets', 'warning');
                    }
                } catch (error) {
                    console.error('Google Sheets update error:', error);
                    showToast('⚠️ Tempahan dikemas kini tetapi gagal dihantar ke Google Sheets', 'warning');
                }
                
                // Sync to Firestore if online with clean data
                if (isOnline) {
                    try {
                        // Clean bookings data before syncing
                        const cleanBookings = bookings.map(booking => {
                            const cleanBooking = {};
                            Object.keys(booking).forEach(key => {
                                cleanBooking[key] = booking[key] !== undefined ? booking[key] : '';
                            });
                            return cleanBooking;
                        });
                        
                        await syncToFirestoreWithRetry('bookings', cleanBookings);
                    } catch (error) {
                        console.error('Firestore sync error:', error);
                        showToast('⚠️ Tempahan dikemas kini tetapi ada masalah dengan Firestore', 'warning');
                    }
                }
                
                generateTimetableGrid();
                populateBookingHistory();
            }
        }

        async function deleteBooking(bookingId) {
            // Delete from Google Sheets first
            try {
                const success = await deleteFromGoogleSheets(bookingId);
                if (!success) {
                    console.warn('Failed to delete from Google Sheets');
                }
            } catch (error) {
                console.error('Failed to delete from Google Sheets:', error);
            }
            
            bookings = bookings.filter(b => b.id !== bookingId);
            localStorage.setItem('bookings', JSON.stringify(bookings));
            
            // Sync to Firestore if online
            if (isOnline) {
                await syncToFirestore('bookings', bookings);
            }
            
            showToast('🗑️ Tempahan dipadam dari semua platform!');
            
            generateTimetableGrid();
            populateBookingHistory();
        }

        // Room management functions
        function populateRoomsList() {
            const container = document.getElementById('roomsList');
            container.innerHTML = '';
            
            rooms.forEach((room, index) => {
                const card = document.createElement('div');
                card.className = 'bg-white border border-gray-300 rounded-lg p-4 card-shadow';
                card.innerHTML = `
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="font-medium text-lg">🏫 ${room.name}</div>
                            <div class="text-sm text-gray-600">ID: ${room.id}</div>
                        </div>
                        <button onclick="deleteRoom(${index})" class="bg-red-500 hover:bg-red-600 text-white p-2 rounded transition-colors">
                            ❌
                        </button>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        async function addRoom(id, name) {
            if (id && name && !rooms.some(r => r.id === id)) {
                rooms.push({ id: id.toLowerCase().replace(/\s+/g, '-'), name });
                localStorage.setItem('rooms', JSON.stringify(rooms));
                
                // Update roomNames object
                roomNames[id.toLowerCase().replace(/\s+/g, '-')] = name;
                
                // Sync to Firestore if online
                if (isOnline) {
                    await syncToFirestore('rooms', rooms);
                }
                
                showToast('Bilik khas berjaya ditambah!');
                populateRoomsList();
                populateRoomSelector();
                return true;
            }
            return false;
        }

        function deleteRoom(index) {
            const room = rooms[index];
            customConfirm(`Adakah anda pasti ingin memadam bilik "${room.name}"?`, async () => {
                // Check if room has bookings
                const hasBookings = bookings.some(b => b.roomId === room.id);
                if (hasBookings) {
                    showToast('Tidak boleh padam bilik yang mempunyai tempahan!', 'error');
                    return;
                }
                
                rooms.splice(index, 1);
                localStorage.setItem('rooms', JSON.stringify(rooms));
                
                // Remove from roomNames object
                delete roomNames[room.id];
                
                // Sync to Firestore if online
                if (isOnline) {
                    await syncToFirestore('rooms', rooms);
                }
                
                showToast('Bilik khas berjaya dipadam!');
                populateRoomsList();
                populateRoomSelector();
                
                // If current room was deleted, switch to first available room
                if (currentRoom === room.id && rooms.length > 0) {
                    currentRoom = rooms[0].id;
                    document.getElementById('roomSelector').value = currentRoom;
                    generateTimetableGrid();
                }
            });
        }

        // Admin functions
        function populateTeachersList() {
            const container = document.getElementById('teachersList');
            container.innerHTML = '';
            
            teachers.forEach((teacherName, index) => {
                const teacherInfo = teacherData.find(t => t.name === teacherName);
                const card = document.createElement('div');
                card.className = 'bg-white border border-gray-300 rounded-lg p-4 card-shadow';
                
                let detailsHTML = '';
                if (teacherInfo && (teacherInfo.classes?.length > 0 || teacherInfo.subjects?.length > 0)) {
                    detailsHTML = `
                        <div class="mt-2 text-sm text-gray-600">
                            ${teacherInfo.classes?.length > 0 ? `
                                <div class="mb-1">
                                    <span class="font-medium">🏫 Kelas:</span> ${teacherInfo.classes.join(', ')}
                                </div>
                            ` : ''}
                            ${teacherInfo.subjects?.length > 0 ? `
                                <div>
                                    <span class="font-medium">📚 Mata Pelajaran:</span> ${teacherInfo.subjects.join(', ')}
                                </div>
                            ` : ''}
                        </div>
                    `;
                }
                
                card.innerHTML = `
                    <div class="flex items-start justify-between">
                        <div class="flex-1">
                            <div class="font-medium text-lg">👨‍🏫 ${teacherName}</div>
                            ${detailsHTML}
                        </div>
                        <div class="flex gap-2 ml-2">
                            <button onclick="editTeacher(${index})" class="bg-blue-500 hover:bg-blue-600 text-white p-2 rounded transition-colors" title="Edit Guru">
                                ✏️
                            </button>
                            <button onclick="deleteTeacher(${index})" class="bg-red-500 hover:bg-red-600 text-white p-2 rounded transition-colors" title="Padam Guru">
                                ❌
                            </button>
                        </div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function populateSubjectsList() {
            const container = document.getElementById('subjectsList');
            container.innerHTML = '';
            
            subjects.forEach((subject, index) => {
                const card = document.createElement('div');
                card.className = 'bg-white border border-gray-300 rounded-lg p-4 card-shadow';
                card.innerHTML = `
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="font-medium text-lg">📚 ${subject}</div>
                        </div>
                        <button onclick="deleteSubject(${index})" class="bg-red-500 hover:bg-red-600 text-white p-2 rounded transition-colors">
                            ❌
                        </button>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function populateClassesList() {
            const container = document.getElementById('classesList');
            container.innerHTML = '';
            
            classes.forEach((cls, index) => {
                const card = document.createElement('div');
                card.className = 'bg-white border border-gray-300 rounded-lg p-4 card-shadow';
                card.innerHTML = `
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="font-medium text-lg">🏫 ${cls.name}</div>
                            <div class="text-sm text-gray-600">Tahun ${cls.year}</div>
                        </div>
                        <button onclick="deleteClass(${index})" class="bg-red-500 hover:bg-red-600 text-white p-2 rounded transition-colors">
                            ❌
                        </button>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        async function addTeacher(name) {
            if (name && !teachers.includes(name)) {
                teachers.push(name);
                localStorage.setItem('teachers', JSON.stringify(teachers));
                
                // Sync to Firestore if online with proper error handling
                if (isOnline) {
                    try {
                        const cleanTeachers = teachers.map((teacherName, idx) => ({ 
                            name: teacherName || '', 
                            index: idx 
                        }));
                        
                        const success = await syncToFirestoreWithRetry('teachers', cleanTeachers);
                        
                        if (success) {
                            showToast('✅ Guru berjaya ditambah dan disimpan ke database!');
                        } else {
                            showToast('⚠️ Guru ditambah tetapi ada masalah dengan database', 'warning');
                        }
                    } catch (error) {
                        console.error('Error syncing teacher:', error);
                        showToast('⚠️ Guru ditambah tetapi gagal disimpan ke database', 'warning');
                    }
                } else {
                    showToast('📱 Guru berjaya ditambah (offline)!');
                }
                
                populateTeachersList();
                populateDropdowns();
                return true;
            }
            return false;
        }

        function editTeacher(index) {
            const teacherName = teachers[index];
            const teacherInfo = teacherData.find(t => t.name === teacherName) || { name: teacherName, classes: [], subjects: [] };
            
            // Set teacher name
            document.getElementById('editTeacherName').value = teacherName;
            
            // Populate classes checkboxes
            const classesContainer = document.getElementById('editTeacherClasses');
            classesContainer.innerHTML = '';
            classes.forEach(cls => {
                const div = document.createElement('div');
                div.className = 'flex items-center';
                div.innerHTML = `
                    <input type="checkbox" id="editClass_${cls.name}" value="${cls.name}" 
                           ${teacherInfo.classes?.includes(cls.name) ? 'checked' : ''}
                           class="mr-2 rounded border-gray-300 text-cyan-600 focus:ring-cyan-500">
                    <label for="editClass_${cls.name}" class="text-sm">${cls.name}</label>
                `;
                classesContainer.appendChild(div);
            });
            
            // Populate subjects checkboxes
            const subjectsContainer = document.getElementById('editTeacherSubjects');
            subjectsContainer.innerHTML = '';
            subjects.forEach(subject => {
                const div = document.createElement('div');
                div.className = 'flex items-center';
                div.innerHTML = `
                    <input type="checkbox" id="editSubject_${subject}" value="${subject}" 
                           ${teacherInfo.subjects?.includes(subject) ? 'checked' : ''}
                           class="mr-2 rounded border-gray-300 text-cyan-600 focus:ring-cyan-500">
                    <label for="editSubject_${subject}" class="text-sm">${subject}</label>
                `;
                subjectsContainer.appendChild(div);
            });
            
            // Store the index for saving
            document.getElementById('editTeacherForm').dataset.teacherIndex = index;
            
            // Show modal
            document.getElementById('editTeacherModal').classList.add('show');
        }

        async function saveTeacherEdit(index, newName, selectedClasses, selectedSubjects) {
            const oldName = teachers[index];
            
            // Check if name changed and if new name already exists
            if (newName !== oldName && teachers.includes(newName)) {
                showToast('Nama guru sudah wujud!', 'error');
                return false;
            }
            
            // Update teacher name
            teachers[index] = newName;
            
            // Update teacher data
            const teacherInfoIndex = teacherData.findIndex(t => t.name === oldName);
            if (teacherInfoIndex !== -1) {
                teacherData[teacherInfoIndex] = {
                    name: newName,
                    classes: selectedClasses,
                    subjects: selectedSubjects
                };
            } else {
                teacherData.push({
                    name: newName,
                    classes: selectedClasses,
                    subjects: selectedSubjects
                });
            }
            
            // Update bookings if teacher name changed
            if (newName !== oldName) {
                bookings.forEach(booking => {
                    if (booking.teacherName === oldName) {
                        booking.teacherName = newName;
                    }
                });
                localStorage.setItem('bookings', JSON.stringify(bookings));
            }
            
            // Save to localStorage
            localStorage.setItem('teachers', JSON.stringify(teachers));
            localStorage.setItem('teacherData', JSON.stringify(teacherData));
            
            // Sync to Firestore if online with proper error handling
            if (isOnline) {
                try {
                    // Clean data before syncing
                    const cleanTeachers = teachers.map((name, idx) => ({ 
                        name: name || '', 
                        index: idx 
                    }));
                    
                    const cleanTeacherData = teacherData.map((teacher, idx) => ({
                        name: teacher.name || '',
                        classes: teacher.classes || [],
                        subjects: teacher.subjects || [],
                        index: idx
                    }));
                    
                    const success1 = await syncToFirestoreWithRetry('teachers', cleanTeachers);
                    const success2 = await syncToFirestoreWithRetry('teacherData', cleanTeacherData);
                    
                    if (newName !== oldName) {
                        const cleanBookings = bookings.map(booking => {
                            const cleanBooking = {};
                            Object.keys(booking).forEach(key => {
                                cleanBooking[key] = booking[key] !== undefined ? booking[key] : '';
                            });
                            return cleanBooking;
                        });
                        await syncToFirestoreWithRetry('bookings', cleanBookings);
                    }
                    
                    if (success1 && success2) {
                        showToast('✅ Maklumat guru berjaya dikemas kini dan disimpan ke database!');
                    } else {
                        showToast('⚠️ Maklumat guru dikemas kini tetapi ada masalah dengan database', 'warning');
                    }
                } catch (error) {
                    console.error('Error syncing teacher data:', error);
                    showToast('⚠️ Maklumat guru dikemas kini tetapi gagal disimpan ke database', 'warning');
                }
            } else {
                showToast('📱 Maklumat guru dikemas kini (offline)');
            }
            
            populateTeachersList();
            populateDropdowns();
            populateBookingHistory();
            generateTimetableGrid();
            
            return true;
        }

        function deleteTeacher(index) {
            customConfirm('Adakah anda pasti ingin memadam guru ini?', async () => {
                teachers.splice(index, 1);
                localStorage.setItem('teachers', JSON.stringify(teachers));
                
                // Sync to Firestore if online
                if (isOnline) {
                    await syncToFirestore('teachers', teachers.map(name => ({ name })));
                }
                
                showToast('Guru berjaya dipadam!');
                populateTeachersList();
                populateDropdowns();
            });
        }

        async function addSubject(name) {
            if (name && !subjects.includes(name)) {
                subjects.push(name);
                localStorage.setItem('subjects', JSON.stringify(subjects));
                
                // Sync to Firestore if online
                if (isOnline) {
                    await syncToFirestore('subjects', subjects.map(name => ({ name })));
                }
                
                showToast('Mata pelajaran berjaya ditambah!');
                populateSubjectsList();
                populateDropdowns();
                return true;
            }
            return false;
        }

        function deleteSubject(index) {
            customConfirm('Adakah anda pasti ingin memadam mata pelajaran ini?', async () => {
                subjects.splice(index, 1);
                localStorage.setItem('subjects', JSON.stringify(subjects));
                
                // Sync to Firestore if online
                if (isOnline) {
                    await syncToFirestore('subjects', subjects.map(name => ({ name })));
                }
                
                showToast('Mata pelajaran berjaya dipadam!');
                populateSubjectsList();
                populateDropdowns();
            });
        }

        async function addClass(name, year) {
            if (name && year) {
                const fullClassName = `${year} ${name}`;
                if (!classes.some(cls => cls.name === fullClassName)) {
                    classes.push({ name: fullClassName, year: parseInt(year) });
                    localStorage.setItem('classes', JSON.stringify(classes));
                    
                    // Sync to Firestore if online
                    if (isOnline) {
                        await syncToFirestore('classes', classes);
                    }
                    
                    showToast('Kelas berjaya ditambah!');
                    populateClassesList();
                    populateDropdowns();
                    return true;
                }
            }
            return false;
        }

        function deleteClass(index) {
            customConfirm('Adakah anda pasti ingin memadam kelas ini?', async () => {
                classes.splice(index, 1);
                localStorage.setItem('classes', JSON.stringify(classes));
                
                // Sync to Firestore if online
                if (isOnline) {
                    await syncToFirestore('classes', classes);
                }
                
                showToast('Kelas berjaya dipadam!');
                populateClassesList();
                populateDropdowns();
            });
        }

        // Unified Excel/CSV Processing Functions
        function parseCSV(csvText) {
            const lines = csvText.trim().split('\n');
            const headers = lines[0].split(',').map(h => h.trim().toLowerCase());
            const data = [];
            
            for (let i = 1; i < lines.length; i++) {
                const values = lines[i].split(',').map(v => v.trim());
                if (values.length === headers.length && values.some(v => v)) {
                    const row = {};
                    headers.forEach((header, index) => {
                        row[header] = values[index];
                    });
                    data.push(row);
                }
            }
            
            return data;
        }

        async function processUnifiedData(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                
                reader.onload = function(e) {
                    try {
                        let data = [];
                        
                        if (file.name.endsWith('.csv')) {
                            data = parseCSV(e.target.result);
                        } else {
                            // For Excel files, we'll treat as CSV for now
                            // In a real implementation, you'd use a library like SheetJS
                            showToast('Untuk fail Excel, sila convert ke CSV dahulu', 'warning');
                            reject('Excel files need to be converted to CSV');
                            return;
                        }
                        
                        // Validate headers
                        if (data.length === 0) {
                            reject('Fail kosong atau format tidak sah');
                            return;
                        }
                        
                        const firstRow = data[0];
                        const requiredHeaders = ['guru', 'kelas', 'mata_pelajaran'];
                        const hasValidHeaders = requiredHeaders.every(header => 
                            Object.keys(firstRow).includes(header)
                        );
                        
                        if (!hasValidHeaders) {
                            reject(`Header tidak sah. Diperlukan: ${requiredHeaders.join(', ')}`);
                            return;
                        }
                        
                        // Process data
                        const processedData = processTeacherData(data);
                        resolve(processedData);
                        
                    } catch (error) {
                        reject('Ralat memproses fail: ' + error.message);
                    }
                };
                
                reader.onerror = () => reject('Ralat membaca fail');
                reader.readAsText(file);
            });
        }

        function processTeacherData(rawData) {
            const teacherMap = new Map();
            const uniqueClasses = new Set();
            const uniqueSubjects = new Set();
            
            rawData.forEach(row => {
                const teacherName = row.guru?.trim();
                const className = row.kelas?.trim();
                const subject = row.mata_pelajaran?.trim();
                
                if (!teacherName || !className || !subject) return;
                
                // Add to unique sets
                uniqueClasses.add(className);
                uniqueSubjects.add(subject);
                
                // Process teacher data
                if (!teacherMap.has(teacherName)) {
                    teacherMap.set(teacherName, {
                        name: teacherName,
                        classes: new Set(),
                        subjects: new Set()
                    });
                }
                
                const teacher = teacherMap.get(teacherName);
                teacher.classes.add(className);
                teacher.subjects.add(subject);
            });
            
            // Convert to arrays
            const processedTeachers = Array.from(teacherMap.values()).map(teacher => ({
                name: teacher.name,
                classes: Array.from(teacher.classes),
                subjects: Array.from(teacher.subjects)
            }));
            
            const processedClasses = Array.from(uniqueClasses).map(className => {
                const parts = className.split(' ');
                const year = parseInt(parts[0]);
                return {
                    name: className,
                    year: isNaN(year) ? 1 : year
                };
            });
            
            return {
                teachers: processedTeachers,
                teacherNames: processedTeachers.map(t => t.name),
                classes: processedClasses,
                subjects: Array.from(uniqueSubjects)
            };
        }

        function showDataPreview(processedData) {
            const previewSection = document.getElementById('dataPreview');
            const teachersPreview = document.getElementById('previewTeachers');
            const classesPreview = document.getElementById('previewClasses');
            const subjectsPreview = document.getElementById('previewSubjects');
            
            // Show teachers with their details
            teachersPreview.innerHTML = processedData.teachers.map((teacher, index) => `
                <div class="mb-2 p-2 bg-white rounded border">
                    <div class="font-medium">${index + 1}. ${teacher.name}</div>
                    <div class="text-xs text-gray-600">
                        Kelas: ${teacher.classes.join(', ')}<br>
                        Mata Pelajaran: ${teacher.subjects.join(', ')}
                    </div>
                </div>
            `).join('');
            
            // Show classes
            classesPreview.innerHTML = processedData.classes.map((cls, index) => `
                <div class="mb-1">${index + 1}. ${cls.name} (Tahun ${cls.year})</div>
            `).join('');
            
            // Show subjects
            subjectsPreview.innerHTML = processedData.subjects.map((subject, index) => `
                <div class="mb-1">${index + 1}. ${subject}</div>
            `).join('');
            
            previewSection.classList.remove('hidden');
        }

        async function uploadUnifiedData(file) {
            try {
                showToast('Memproses fail...', 'info');
                
                const processedData = await processUnifiedData(file);
                
                // Show preview first
                showDataPreview(processedData);
                
                // Update global variables
                teachers = processedData.teacherNames;
                teacherData = processedData.teachers;
                classes = processedData.classes;
                subjects = processedData.subjects;
                
                // Save to localStorage first
                localStorage.setItem('teachers', JSON.stringify(teachers));
                localStorage.setItem('teacherData', JSON.stringify(teacherData));
                localStorage.setItem('classes', JSON.stringify(classes));
                localStorage.setItem('subjects', JSON.stringify(subjects));
                
                // Sync to Firestore if online
                if (isOnline) {
                    try {
                        updateConnectionStatus('syncing');
                        
                        // Prepare data for Firestore with proper structure
                        const teachersForFirestore = teachers.map((name, index) => ({ 
                            name: name,
                            index: index 
                        }));
                        
                        const teacherDataForFirestore = teacherData.map((teacher, index) => ({
                            name: teacher.name,
                            classes: teacher.classes || [],
                            subjects: teacher.subjects || [],
                            index: index
                        }));
                        
                        const classesForFirestore = classes.map((cls, index) => ({
                            name: cls.name,
                            year: cls.year,
                            index: index
                        }));
                        
                        const subjectsForFirestore = subjects.map((name, index) => ({ 
                            name: name,
                            index: index 
                        }));
                        
                        // Sync each collection individually with better error handling
                        let successCount = 0;
                        let errorMessages = [];
                        
                        // Sync teachers
                        try {
                            const success = await syncToFirestoreWithRetry('teachers', teachersForFirestore);
                            if (success) successCount++;
                            else errorMessages.push('teachers');
                        } catch (error) {
                            console.error('Teachers sync error:', error);
                            errorMessages.push('teachers');
                        }
                        
                        // Sync teacher data
                        try {
                            const success = await syncToFirestoreWithRetry('teacherData', teacherDataForFirestore);
                            if (success) successCount++;
                            else errorMessages.push('teacherData');
                        } catch (error) {
                            console.error('TeacherData sync error:', error);
                            errorMessages.push('teacherData');
                        }
                        
                        // Sync classes
                        try {
                            const success = await syncToFirestoreWithRetry('classes', classesForFirestore);
                            if (success) successCount++;
                            else errorMessages.push('classes');
                        } catch (error) {
                            console.error('Classes sync error:', error);
                            errorMessages.push('classes');
                        }
                        
                        // Sync subjects
                        try {
                            const success = await syncToFirestoreWithRetry('subjects', subjectsForFirestore);
                            if (success) successCount++;
                            else errorMessages.push('subjects');
                        } catch (error) {
                            console.error('Subjects sync error:', error);
                            errorMessages.push('subjects');
                        }
                        
                        // Show appropriate message based on results
                        if (successCount === 4) {
                            updateConnectionStatus('online');
                            showToast(`✅ Data berjaya diimport dan disimpan ke semua platform! ${teachers.length} guru, ${classes.length} kelas, ${subjects.length} mata pelajaran`);
                        } else if (successCount > 0) {
                            updateConnectionStatus('online');
                            showToast(`⚠️ Data diimport. ${successCount}/4 koleksi berjaya disimpan ke Firestore. Gagal: ${errorMessages.join(', ')}`, 'warning');
                        } else {
                            updateConnectionStatus('error');
                            showToast(`⚠️ Data diimport ke LocalStorage sahaja. Semua sync Firestore gagal.`, 'warning');
                        }
                        
                    } catch (error) {
                        updateConnectionStatus('error');
                        console.error('Firestore sync error:', error);
                        showToast(`⚠️ Data diimport ke LocalStorage sahaja. Ralat Firestore: ${error.message}`, 'warning');
                    }
                } else {
                    showToast(`📱 Data diimport ke LocalStorage (offline)! ${teachers.length} guru, ${classes.length} kelas, ${subjects.length} mata pelajaran`);
                }
                
                // Update UI
                populateTeachersList();
                populateSubjectsList();
                populateClassesList();
                populateDropdowns();
                
            } catch (error) {
                showToast('Ralat: ' + error, 'error');
                console.error('Upload error:', error);
            }
        }

        // Reset functions with Firestore deletion
        async function deleteFirestoreCollection(collectionName) {
            if (!isOnline) return false;
            
            try {
                const snapshot = await db.collection(collectionName).get();
                const batch = db.batch();
                
                snapshot.docs.forEach(doc => {
                    batch.delete(doc.ref);
                });
                
                await batch.commit();
                return true;
            } catch (error) {
                console.error(`Error deleting ${collectionName}:`, error);
                return false;
            }
        }

        function resetBookings() {
            customConfirm('Adakah anda pasti ingin memadam semua tempahan? Tindakan ini tidak boleh dibatalkan dan akan memadam dari semua platform (LocalStorage, Firestore, Google Sheets).', async () => {
                bookings = [];
                localStorage.setItem('bookings', JSON.stringify(bookings));
                
                // Delete from Firestore
                if (isOnline) {
                    const success = await deleteFirestoreCollection('bookings');
                    if (success) {
                        showToast('✅ Semua tempahan telah dipadam dari semua platform!');
                    } else {
                        showToast('⚠️ Tempahan dipadam dari LocalStorage tetapi ada masalah dengan Firestore', 'warning');
                    }
                } else {
                    showToast('📱 Tempahan dipadam dari LocalStorage (offline)');
                }
                
                generateTimetableGrid();
                populateBookingHistory();
            });
        }

        function resetTeachers() {
            customConfirm('Adakah anda pasti ingin memadam semua guru? Tindakan ini tidak boleh dibatalkan dan akan memadam dari semua platform.', async () => {
                teachers = [];
                teacherData = [];
                localStorage.setItem('teachers', JSON.stringify(teachers));
                localStorage.setItem('teacherData', JSON.stringify(teacherData));
                
                // Delete from Firestore
                if (isOnline) {
                    const success1 = await deleteFirestoreCollection('teachers');
                    const success2 = await deleteFirestoreCollection('teacherData');
                    if (success1 && success2) {
                        showToast('✅ Semua data guru telah dipadam dari semua platform!');
                    } else {
                        showToast('⚠️ Data guru dipadam dari LocalStorage tetapi ada masalah dengan Firestore', 'warning');
                    }
                } else {
                    showToast('📱 Data guru dipadam dari LocalStorage (offline)');
                }
                
                populateTeachersList();
                populateDropdowns();
                populateBookingHistory();
            });
        }

        function resetSubjects() {
            customConfirm('Adakah anda pasti ingin memadam semua mata pelajaran? Tindakan ini tidak boleh dibatalkan dan akan memadam dari semua platform.', async () => {
                subjects = [];
                localStorage.setItem('subjects', JSON.stringify(subjects));
                
                // Delete from Firestore
                if (isOnline) {
                    const success = await deleteFirestoreCollection('subjects');
                    if (success) {
                        showToast('✅ Semua mata pelajaran telah dipadam dari semua platform!');
                    } else {
                        showToast('⚠️ Mata pelajaran dipadam dari LocalStorage tetapi ada masalah dengan Firestore', 'warning');
                    }
                } else {
                    showToast('📱 Mata pelajaran dipadam dari LocalStorage (offline)');
                }
                
                populateSubjectsList();
                populateDropdowns();
            });
        }

        function resetClasses() {
            customConfirm('Adakah anda pasti ingin memadam semua kelas? Tindakan ini tidak boleh dibatalkan dan akan memadam dari semua platform.', async () => {
                classes = [];
                localStorage.setItem('classes', JSON.stringify(classes));
                
                // Delete from Firestore
                if (isOnline) {
                    const success = await deleteFirestoreCollection('classes');
                    if (success) {
                        showToast('✅ Semua kelas telah dipadam dari semua platform!');
                    } else {
                        showToast('⚠️ Kelas dipadam dari LocalStorage tetapi ada masalah dengan Firestore', 'warning');
                    }
                } else {
                    showToast('📱 Kelas dipadam dari LocalStorage (offline)');
                }
                
                populateClassesList();
                populateDropdowns();
            });
        }

        function resetAll() {
            customConfirm('Adakah anda pasti ingin memadam SEMUA data? Tindakan ini tidak boleh dibatalkan dan akan memadam semua tempahan, guru, mata pelajaran dan kelas dari semua platform (LocalStorage, Firestore, Google Sheets).', async () => {
                bookings = [];
                teachers = [];
                subjects = [];
                classes = [];
                teacherData = [];
                
                localStorage.setItem('bookings', JSON.stringify(bookings));
                localStorage.setItem('teachers', JSON.stringify(teachers));
                localStorage.setItem('subjects', JSON.stringify(subjects));
                localStorage.setItem('classes', JSON.stringify(classes));
                localStorage.setItem('teacherData', JSON.stringify(teacherData));
                
                // Delete from Firestore
                if (isOnline) {
                    const results = await Promise.all([
                        deleteFirestoreCollection('bookings'),
                        deleteFirestoreCollection('teachers'),
                        deleteFirestoreCollection('subjects'),
                        deleteFirestoreCollection('classes'),
                        deleteFirestoreCollection('teacherData')
                    ]);
                    
                    if (results.every(r => r)) {
                        showToast('✅ Semua data telah dipadam dari semua platform!');
                    } else {
                        showToast('⚠️ Data dipadam dari LocalStorage tetapi ada masalah dengan Firestore', 'warning');
                    }
                } else {
                    showToast('📱 Semua data dipadam dari LocalStorage (offline)');
                }
                
                generateTimetableGrid();
                populateTeachersList();
                populateSubjectsList();
                populateClassesList();
                populateDropdowns();
                populateBookingHistory();
            });
        }

        // Booking History Functions
        function populateBookingHistory() {
            const historyContainer = document.getElementById('historyList');
            const statsContainer = document.getElementById('historyStats');
            const teacherFilter = document.getElementById('historyTeacherFilter');
            const roomFilter = document.getElementById('historyRoomFilter');
            
            // Clean and validate bookings data to align with schedule
            const validBookings = [];
            const seenIds = new Set();
            
            bookings.forEach(booking => {
                // Skip if duplicate ID or missing essential data
                if (seenIds.has(booking.id) || !booking.id || !booking.roomId || !booking.teacherName) {
                    return;
                }
                
                // Ensure booking has all required fields with proper values
                const cleanBooking = {
                    id: booking.id,
                    roomId: booking.roomId || '',
                    roomName: booking.roomName || rooms.find(r => r.id === booking.roomId)?.name || roomNames[booking.roomId] || booking.roomId,
                    date: booking.date || '',
                    dayIndex: booking.dayIndex !== undefined ? booking.dayIndex : -1,
                    slotIndex: booking.slotIndex !== undefined ? booking.slotIndex : -1,
                    dayName: booking.dayName || (booking.dayIndex !== undefined ? days[booking.dayIndex] : ''),
                    slotLabel: booking.slotLabel || '',
                    start: booking.start || '',
                    end: booking.end || '',
                    teacherName: booking.teacherName || '',
                    subject: booking.subject || '',
                    className: booking.className || '',
                    notes: booking.notes || '',
                    createdAt: booking.createdAt || '',
                    updatedAt: booking.updatedAt || '',
                    formattedDate: booking.formattedDate || ''
                };
                
                // Validate that booking corresponds to actual schedule slots
                if (cleanBooking.dayIndex >= 0 && cleanBooking.dayIndex < days.length && 
                    cleanBooking.slotIndex >= 0 && cleanBooking.slotIndex < timeSlots.length) {
                    
                    // Check if slot should be bookable (not rehat time)
                    const isRehatSlot = (cleanBooking.dayName !== 'JUMAAT' && timeSlots[cleanBooking.slotIndex] === '10:10–10:30') ||
                                       (cleanBooking.dayName === 'JUMAAT' && cleanBooking.slotIndex === 5);
                    
                    if (!isRehatSlot) {
                        validBookings.push(cleanBooking);
                        seenIds.add(booking.id);
                    }
                }
            });
            
            // Update global bookings array with cleaned data
            if (validBookings.length !== bookings.length) {
                bookings = validBookings;
                localStorage.setItem('bookings', JSON.stringify(bookings));
                console.log(`Cleaned bookings: ${validBookings.length} valid bookings retained`);
            }
            
            // Update teacher filter dropdown (remove duplicates)
            const currentTeacherFilter = teacherFilter.value;
            teacherFilter.innerHTML = '<option value="">Semua Guru</option>';
            const uniqueTeachers = [...new Set(validBookings.map(b => b.teacherName).filter(name => name && name.trim()))];
            uniqueTeachers.sort(); // Sort alphabetically
            uniqueTeachers.forEach(teacher => {
                const option = document.createElement('option');
                option.value = teacher;
                option.textContent = teacher;
                if (teacher === currentTeacherFilter) option.selected = true;
                teacherFilter.appendChild(option);
            });
            
            // Update room filter dropdown (remove duplicates)
            const currentRoomFilter = roomFilter.value;
            roomFilter.innerHTML = '<option value="">Semua Bilik</option>';
            const uniqueRooms = rooms.filter((room, index, self) => 
                index === self.findIndex(r => r.id === room.id)
            );
            uniqueRooms.forEach(room => {
                const option = document.createElement('option');
                option.value = room.id;
                option.textContent = room.name;
                if (room.id === currentRoomFilter) option.selected = true;
                roomFilter.appendChild(option);
            });
            
            // Filter bookings
            let filteredBookings = validBookings;
            
            if (roomFilter.value) {
                filteredBookings = filteredBookings.filter(b => b.roomId === roomFilter.value);
            }
            
            if (teacherFilter.value) {
                filteredBookings = filteredBookings.filter(b => b.teacherName === teacherFilter.value);
            }
            
            // Sort by date and time (most recent first)
            filteredBookings.sort((a, b) => {
                const dateCompare = new Date(b.date) - new Date(a.date);
                if (dateCompare !== 0) return dateCompare;
                
                // If same date, sort by day index then slot index
                if (a.dayIndex !== b.dayIndex) {
                    return b.dayIndex - a.dayIndex;
                }
                return b.slotIndex - a.slotIndex;
            });
            
            // Generate stats (using unique filtered bookings)
            const totalBookings = filteredBookings.length;
            const uniqueRoomsInBookings = [...new Set(filteredBookings.map(b => b.roomId).filter(id => id))].length;
            const uniqueTeachersCount = [...new Set(filteredBookings.map(b => b.teacherName).filter(name => name && name.trim()))].length;
            const uniqueSubjects = [...new Set(filteredBookings.map(b => b.subject).filter(subject => subject && subject.trim()))].length;
            
            // Calculate additional stats
            const thisWeekBookings = filteredBookings.filter(b => {
                const bookingDate = new Date(b.date);
                const weekStart = getWeekStart(new Date());
                const weekEnd = new Date(weekStart);
                weekEnd.setDate(weekEnd.getDate() + 6);
                return bookingDate >= weekStart && bookingDate <= weekEnd;
            }).length;
            
            statsContainer.innerHTML = `
                <div class="bg-blue-50 p-4 rounded-lg text-center">
                    <div class="text-2xl font-bold text-blue-600">${totalBookings}</div>
                    <div class="text-sm text-blue-800">Jumlah Tempahan</div>
                </div>
                <div class="bg-green-50 p-4 rounded-lg text-center">
                    <div class="text-2xl font-bold text-green-600">${uniqueRoomsInBookings}</div>
                    <div class="text-sm text-green-800">Bilik Digunakan</div>
                </div>
                <div class="bg-purple-50 p-4 rounded-lg text-center">
                    <div class="text-2xl font-bold text-purple-600">${uniqueTeachersCount}</div>
                    <div class="text-sm text-purple-800">Guru Aktif</div>
                </div>
                <div class="bg-orange-50 p-4 rounded-lg text-center">
                    <div class="text-2xl font-bold text-orange-600">${thisWeekBookings}</div>
                    <div class="text-sm text-orange-800">Minggu Ini</div>
                </div>
            `;
            
            // Generate history list
            if (filteredBookings.length === 0) {
                historyContainer.innerHTML = `
                    <div class="text-center py-8 text-gray-500">
                        <div class="text-4xl mb-4">📋</div>
                        <div class="text-lg font-medium">Tiada Sejarah Tempahan</div>
                        <div class="text-sm">Tempahan akan dipaparkan di sini setelah dibuat</div>
                    </div>
                `;
                return;
            }
            
            let historyHTML = '<div class="space-y-3">';
            
            filteredBookings.forEach((booking, index) => {
                const dateObj = new Date(booking.date);
                const formattedDate = dateObj.toLocaleDateString('ms-MY', { 
                    weekday: 'short',
                    day: '2-digit', 
                    month: '2-digit', 
                    year: 'numeric' 
                });
                
                // Determine if booking is current/future or past
                const today = new Date();
                today.setHours(0, 0, 0, 0);
                const bookingDateOnly = new Date(booking.date);
                bookingDateOnly.setHours(0,0,0,0); // Ensure we compare dates only
                const isPast = bookingDateOnly < today;
                
                // Get proper time slot label
                let actualTimeSlot = booking.slotLabel;
                if (booking.dayName === 'KHAMIS' && booking.slotIndex < khamisTimeSlots.length) {
                    actualTimeSlot = khamisTimeSlots[booking.slotIndex] || timeSlots[booking.slotIndex];
                } else if (booking.dayName === 'JUMAAT' && booking.slotIndex < jumaatTimeSlots.length) {
                    actualTimeSlot = jumaatTimeSlots[booking.slotIndex] || timeSlots[booking.slotIndex];
                } else if (booking.slotIndex < timeSlots.length) {
                    actualTimeSlot = timeSlots[booking.slotIndex];
                }
                
                const statusBadge = bookingDateOnly >= today ? 
                    '<span class="inline-block px-2 py-1 text-xs bg-green-100 text-green-800 rounded-full">Akan Datang</span>' :
                    '<span class="inline-block px-2 py-1 text-xs bg-gray-100 text-gray-600 rounded-full">Selesai</span>';
                
                historyHTML += `
                    <div class="bg-white border border-gray-200 rounded-lg p-4 hover:shadow-lg hover:border-cyan-400 transition-all ${isPast ? 'opacity-70 hover:opacity-100' : ''} cursor-pointer" onclick="navigateToBooking('${booking.id}')">
                        <div class="flex items-start justify-between">
                            <div class="flex-1">
                                <div class="flex items-center gap-4 mb-2 flex-wrap">
                                    <div class="font-semibold text-gray-800">${index + 1}.</div>
                                    <div class="font-medium text-blue-600">${booking.teacherName}</div>
                                    <div class="text-sm text-gray-600">📅 ${booking.dayName}, ${formattedDate}</div>
                                    <div class="text-sm text-gray-600">🕐 ${actualTimeSlot}</div>
                                    ${statusBadge}
                                </div>
                                <div class="flex items-center gap-6 text-sm text-gray-700 ml-6 flex-wrap">
                                    <div class="flex items-center gap-1">
                                        <span>🏫</span>
                                        <span class="font-medium">${booking.roomName}</span>
                                    </div>
                                    <div class="flex items-center gap-1">
                                        <span>📚</span>
                                        <span>${booking.subject}</span>
                                    </div>
                                    <div class="flex items-center gap-1">
                                        <span>👥</span>
                                        <span>${booking.className}</span>
                                    </div>
                                    ${booking.notes ? `
                                    <div class="flex items-center gap-1">
                                        <span>📝</span>
                                        <span class="text-gray-500 italic">${booking.notes}</span>
                                    </div>
                                    ` : ''}
                                </div>
                                ${booking.createdAt ? `
                                <div class="text-xs text-gray-400 mt-2 ml-6">
                                    Dibuat: ${new Date(booking.createdAt).toLocaleDateString('ms-MY', { 
                                        day: '2-digit', 
                                        month: '2-digit', 
                                        year: 'numeric',
                                        hour: '2-digit',
                                        minute: '2-digit'
                                    })}
                                    ${booking.updatedAt ? ` | Dikemas kini: ${new Date(booking.updatedAt).toLocaleDateString('ms-MY', { 
                                        day: '2-digit', 
                                        month: '2-digit', 
                                        year: 'numeric',
                                        hour: '2-digit',
                                        minute: '2-digit'
                                    })}` : ''}
                                </div>
                                ` : ''}
                            </div>
                            <div class="flex flex-col items-end gap-2 pl-4">
                                <button onclick="rebookSlot('${booking.id}', event)" class="bg-cyan-500 hover:bg-cyan-600 text-white px-3 py-1.5 text-xs rounded-md font-semibold transition-colors shadow-sm w-full text-center">
                                    Tempah Semula
                                </button>
                                <button onclick="openEditModalFromHistory('${booking.id}', event)" class="bg-yellow-500 hover:bg-yellow-600 text-white px-3 py-1.5 text-xs rounded-md font-semibold transition-colors shadow-sm w-full text-center">
                                    Edit
                                </button>
                            </div>
                        </div>
                    </div>
                `;
            });
            
            historyHTML += '</div>';
            historyContainer.innerHTML = historyHTML;
        }

        // Custom confirm function
        function customConfirm(message, callback) {
            document.getElementById('confirmMessage').textContent = message;
            document.getElementById('confirmModal').classList.add('show');
            confirmCallback = callback;
        }

        // Event listeners
        document.addEventListener('DOMContentLoaded', function() {
            // Monitor connection status
            window.addEventListener('online', function() {
                isOnline = true;
                updateConnectionStatus('online');
                showToast('🌐 Sambungan internet dipulihkan!', 'info');
                // Auto-sync when back online
                setTimeout(() => {
                    syncAllData();
                }, 1000);
            });

            window.addEventListener('offline', function() {
                isOnline = false;
                updateConnectionStatus('offline');
                showToast('📱 Tiada sambungan internet. Menggunakan data tempatan.', 'warning');
            });

            // Set initial connection status
            isOnline = navigator.onLine;
            updateConnectionStatus(isOnline ? 'online' : 'offline');
            
            initializeDefaultData();
            updateWeekDisplay();

            // Room selector change
            document.getElementById('roomSelector').addEventListener('change', function() {
                currentRoom = this.value;
                generateTimetableGrid();
                selectedSlots = [];
                updateSelectedSlotsDisplay();
            });

            // Week navigation
            document.getElementById('prevWeekBtn').addEventListener('click', function() {
                currentWeek.setDate(currentWeek.getDate() - 7);
                updateWeekDisplay();
                generateTimetableGrid();
            });

            document.getElementById('nextWeekBtn').addEventListener('click', function() {
                currentWeek.setDate(currentWeek.getDate() + 7);
                updateWeekDisplay();
                generateTimetableGrid();
            });

            document.getElementById('currentWeekBtn').addEventListener('click', function() {
                currentWeek = new Date();
                updateWeekDisplay();
                generateTimetableGrid();
            });

            // Sync button
            document.getElementById('syncBtn').addEventListener('click', function() {
                if (isOnline) {
                    syncAllData();
                } else {
                    showToast('Tiada sambungan internet untuk sync!', 'error');
                }
            });

            // Added: Event listener for teacher dropdown to filter subjects and classes
            document.getElementById('teacherName').addEventListener('change', function() {
                filterSubjectsAndClasses(this.value, 'subject', 'className');
            });


            // Booking form
            document.getElementById('bookingForm').addEventListener('submit', function(e) {
                e.preventDefault();
                
                const formData = {
                    teacherName: document.getElementById('teacherName').value,
                    subject: document.getElementById('subject').value,
                    className: document.getElementById('className').value,
                    notes: document.getElementById('notes').value
                };
                
                saveBooking(formData);
                document.getElementById('bookingModal').classList.remove('show');
                selectedSlots = [];
                updateSlotSelection();
                updateSelectedSlotsDisplay();
                this.reset();
            });

            // Edit booking form
            document.getElementById('editBookingForm').addEventListener('submit', function(e) {
                e.preventDefault();
                
                const formData = {
                    subject: document.getElementById('editSubject').value,
                    className: document.getElementById('editClassName').value,
                    notes: document.getElementById('editNotes').value
                };
                
                updateBooking(formData);
                document.getElementById('editBookingModal').classList.remove('show');
            });

            // Delete booking
            document.getElementById('deleteBooking').addEventListener('click', function() {
                deleteBooking(editingBooking.id);
                document.getElementById('editBookingModal').classList.remove('show');
            });

            // Modal close buttons
            document.getElementById('closeBookingModal').addEventListener('click', function() {
                document.getElementById('bookingModal').classList.remove('show');
            });

            document.getElementById('cancelBooking').addEventListener('click', function() {
                document.getElementById('bookingModal').classList.remove('show');
            });

            document.getElementById('closeEditModal').addEventListener('click', function() {
                document.getElementById('editBookingModal').classList.remove('show');
            });

            document.getElementById('cancelEdit').addEventListener('click', function() {
                document.getElementById('editBookingModal').classList.remove('show');
            });

            // Admin panel
            document.getElementById('adminBtn').addEventListener('click', function() {
                document.getElementById('adminPasswordModal').classList.add('show');
                document.getElementById('adminPassword').focus();
            });

            // Admin password modal
            document.getElementById('submitPassword').addEventListener('click', function() {
                const password = document.getElementById('adminPassword').value;
                if (password === 'admin123') {
                    document.getElementById('adminPasswordModal').classList.remove('show');
                    document.getElementById('adminModal').classList.add('show');
                    document.getElementById('adminPassword').value = '';
                    document.getElementById('passwordError').classList.add('hidden');
                    populateTeachersList();
                    populateSubjectsList();
                    populateClassesList();
                    populateRoomsList();
                    populateBookingHistory();
                } else {
                    document.getElementById('passwordError').classList.remove('hidden');
                    document.getElementById('adminPassword').value = '';
                    document.getElementById('adminPassword').focus();
                }
            });

            document.getElementById('closePasswordModal').addEventListener('click', function() {
                document.getElementById('adminPasswordModal').classList.remove('show');
                document.getElementById('adminPassword').value = '';
                document.getElementById('passwordError').classList.add('hidden');
            });

            document.getElementById('cancelPassword').addEventListener('click', function() {
                document.getElementById('adminPasswordModal').classList.remove('show');
                document.getElementById('adminPassword').value = '';
                document.getElementById('passwordError').classList.add('hidden');
            });

            // Allow Enter key to submit password
            document.getElementById('adminPassword').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    document.getElementById('submitPassword').click();
                }
            });

            document.getElementById('closeAdminModal').addEventListener('click', function() {
                document.getElementById('adminModal').classList.remove('show');
            });

            // Admin tabs
            document.querySelectorAll('.admin-tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    const tabName = this.dataset.tab;
                    
                    document.querySelectorAll('.admin-tab').forEach(t => t.classList.remove('active'));
                    document.querySelectorAll('.admin-content').forEach(c => c.classList.add('hidden'));
                    
                    this.classList.add('active');
                    document.getElementById(tabName + 'Tab').classList.remove('hidden');
                });
            });

            // Add teacher
            document.getElementById('addTeacherBtn').addEventListener('click', function() {
                const name = document.getElementById('newTeacherName').value.trim();
                if (name) {
                    if (addTeacher(name)) {
                        document.getElementById('newTeacherName').value = '';
                    } else {
                        showToast('Guru sudah wujud!', 'error');
                    }
                } else {
                    showToast('Sila masukkan nama guru.', 'error');
                }
            });

            // Add subject
            document.getElementById('addSubjectBtn').addEventListener('click', function() {
                const name = document.getElementById('newSubjectName').value.trim();
                if (name) {
                    if (addSubject(name)) {
                        document.getElementById('newSubjectName').value = '';
                    } else {
                        showToast('Mata pelajaran sudah wujud!', 'error');
                    }
                } else {
                    showToast('Sila masukkan nama mata pelajaran.', 'error');
                }
            });

            // Add class
            document.getElementById('addClassBtn').addEventListener('click', function() {
                const name = document.getElementById('newClassName').value.trim();
                const year = document.getElementById('newClassYear').value;
                
                if (name && year) {
                    if (addClass(name, year)) {
                        document.getElementById('newClassName').value = '';
                        document.getElementById('newClassYear').value = '';
                    } else {
                        showToast('Kelas sudah wujud!', 'error');
                    }
                } else {
                    showToast('Sila lengkapkan semua maklumat kelas.', 'error');
                }
            });

            // Add room
            document.getElementById('addRoomBtn').addEventListener('click', function() {
                const id = document.getElementById('newRoomId').value.trim();
                const name = document.getElementById('newRoomName').value.trim();
                
                if (id && name) {
                    if (addRoom(id, name)) {
                        document.getElementById('newRoomId').value = '';
                        document.getElementById('newRoomName').value = '';
                    } else {
                        showToast('Bilik sudah wujud atau ID tidak sah!', 'error');
                    }
                } else {
                    showToast('Sila lengkapkan ID dan nama bilik.', 'error');
                }
            });

            // Reset buttons
            document.getElementById('resetBookingsBtn').addEventListener('click', resetBookings);
            document.getElementById('resetTeachersBtn').addEventListener('click', resetTeachers);
            document.getElementById('resetSubjectsBtn').addEventListener('click', resetSubjects);
            document.getElementById('resetClassesBtn').addEventListener('click', resetClasses);
            document.getElementById('resetAllBtn').addEventListener('click', resetAll);

            // Selected slots buttons
            document.getElementById('clearSelectionBtn').addEventListener('click', function() {
                selectedSlots = [];
                updateSlotSelection();
                updateSelectedSlotsDisplay();
            });

            document.getElementById('bookSelectedBtn').addEventListener('click', function() {
                if (selectedSlots.length > 0) {
                    openBookingModal();
                }
            });

            // Unified Excel/CSV Upload button
            document.getElementById('uploadUnifiedBtn').addEventListener('click', function() {
                const fileInput = document.getElementById('unifiedDataFile');
                if (fileInput.files.length > 0) {
                    uploadUnifiedData(fileInput.files[0]);
                    fileInput.value = '';
                } else {
                    showToast('Sila pilih fail Excel/CSV untuk diimport.', 'error');
                }
            });

            // History filters
            document.getElementById('historyRoomFilter').addEventListener('change', populateBookingHistory);
            document.getElementById('historyTeacherFilter').addEventListener('change', populateBookingHistory);
            document.getElementById('clearHistoryFilters').addEventListener('click', function() {
                document.getElementById('historyRoomFilter').value = '';
                document.getElementById('historyTeacherFilter').value = '';
                populateBookingHistory();
            });

            // Confirmation modal handlers
            document.getElementById('confirmYes').addEventListener('click', function() {
                document.getElementById('confirmModal').classList.remove('show');
                if (confirmCallback) {
                    confirmCallback();
                    confirmCallback = null;
                }
            });

            document.getElementById('confirmNo').addEventListener('click', function() {
                document.getElementById('confirmModal').classList.remove('show');
                confirmCallback = null;
            });

            // Edit teacher form
            document.getElementById('editTeacherForm').addEventListener('submit', function(e) {
                e.preventDefault();
                
                const index = parseInt(this.dataset.teacherIndex);
                const newName = document.getElementById('editTeacherName').value.trim();
                
                // Get selected classes
                const selectedClasses = [];
                document.querySelectorAll('#editTeacherClasses input[type="checkbox"]:checked').forEach(checkbox => {
                    selectedClasses.push(checkbox.value);
                });
                
                // Get selected subjects
                const selectedSubjects = [];
                document.querySelectorAll('#editTeacherSubjects input[type="checkbox"]:checked').forEach(checkbox => {
                    selectedSubjects.push(checkbox.value);
                });
                
                if (newName) {
                    saveTeacherEdit(index, newName, selectedClasses, selectedSubjects).then(success => {
                        if (success) {
                            document.getElementById('editTeacherModal').classList.remove('show');
                        }
                    });
                } else {
                    showToast('Sila masukkan nama guru.', 'error');
                }
            });

            // Edit teacher modal close buttons
            document.getElementById('closeEditTeacherModal').addEventListener('click', function() {
                document.getElementById('editTeacherModal').classList.remove('show');
            });

            document.getElementById('cancelEditTeacher').addEventListener('click', function() {
                document.getElementById('editTeacherModal').classList.remove('show');
            });

            // Close modals when clicking outside
            document.querySelectorAll('.modal').forEach(modal => {
                modal.addEventListener('click', function(e) {
                    if (e.target === this) {
                        this.classList.remove('show');
                    }
                });
            });
        });

        // Make functions globally available for onclick handlers
        window.deleteTeacher = deleteTeacher;
        window.editTeacher = editTeacher;
        window.deleteSubject = deleteSubject;
        window.deleteClass = deleteClass;
        window.deleteRoom = deleteRoom;
        window.rebookSlot = rebookSlot;
        window.navigateToBooking = navigateToBooking;
        window.openEditModalFromHistory = openEditModalFromHistory;
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'97a7e61d016c1fe1',t:'MTc1NzA5ODA4Ni4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>


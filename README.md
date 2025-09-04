# Anudit-Panthi
import React, { useState, useEffect, createContext, useContext } from 'react';
import { User, Building2, AlertTriangle, CheckCircle, XCircle, Clock, LogOut, UserPlus, FileText, Eye, Lock } from 'lucide-react';

// Mock Data
const mockData = {
  users: {
    'doctor001': {
      id: 'doctor001',
      username: 'doctor001',
      password: 'password123',
      role: 'doctor',
      name: 'Dr. Alice Smith',
      organization: 'SAAS Hospital',
      portal: 'hospital'
    },
    'patient001': {
      id: 'patient001',
      username: 'patient001',
      password: 'patient123',
      role: 'patient',
      name: 'John Doe',
      patientId: 'patient-demo-001',
      portal: 'patient'
    },
    'clinical001': {
      id: 'clinical001',
      username: 'clinical001',
      password: 'clinical123',
      role: 'clinical',
      name: 'Dr. Sarah Wilson',
      organization: 'City Medical Clinic',
      portal: 'clinic'
    },
    'receptionist001': {
      id: 'receptionist001',
      username: 'receptionist001',
      password: 'reception123',
      role: 'receptionist',
      name: 'Emma Thompson',
      organization: 'SAAS Hospital',
      portal: 'hospital'
    },
    'nurse001': {
      id: 'nurse001',
      username: 'nurse001',
      password: 'nurse123',
      role: 'nurse',
      name: 'Nurse Mary Johnson',
      organization: 'SAAS Hospital',
      portal: 'hospital'
    }
  },
  patients: {
    'patient-demo-001': {
      resourceType: 'Patient',
      id: 'patient-demo-001',
      name: [{ family: 'Doe', given: ['John'] }],
      gender: 'male',
      birthDate: '1980-01-15',
      telecom: [
        { system: 'email', value: 'john.doe@email.com' },
        { system: 'phone', value: '555-0123' }
      ],
      healthInfo: []
    }
  },
  transferRequests: {
    'patient-demo-001': [
      {
        id: 'demo-request-001',
        patientId: 'patient-demo-001',
        requestingUser: 'Dr. Alice Smith',
        requestingUserId: 'doctor001',
        requestingOrganization: 'SAAS Hospital',
        requestingPortal: 'hospital',
        targetStaff: 'Dr. Alice Smith',
        targetStaffId: 'doctor001',
        targetOrganization: 'SAAS Hospital',
        targetPortal: 'hospital',
        reason: 'Primary care and medical management',
        status: 'pending',
        requestedAt: new Date().toISOString(),
        priority: 'high',
        isBasic: false
      }
    ]
  },
  accessLogs: {
    'patient-demo-001': []
  }
};

// Password validation function
const validatePassword = (password) => {
  const errors = [];
  if (password.length < 8) {
    errors.push('Password must be at least 8 characters long');
  }
  if (!/[A-Z]/.test(password)) {
    errors.push('Password must contain at least one uppercase letter');
  }
  if (!/[a-z]/.test(password)) {
    errors.push('Password must contain at least one lowercase letter');
  }
  if (!/[0-9]/.test(password)) {
    errors.push('Password must contain at least one number');
  }
  if (!/[!@#$%^&*(),.?":{}|<>]/.test(password)) {
    errors.push('Password must contain at least one special character (!@#$%^&*(),.?":{}|<>)');
  }
  
  // Check for common weak passwords
  const commonPasswords = ['password', '12345678', 'qwerty123', 'admin123', 'welcome123'];
  if (commonPasswords.includes(password.toLowerCase())) {
    errors.push('Password is too common. Please choose a more secure password');
  }
  return errors;
};

// Auth Context
const AuthContext = createContext();

const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(null);

  useEffect(() => {
    const storedUser = JSON.parse(sessionStorage.getItem('user') || 'null');
    const storedToken = sessionStorage.getItem('token');
    if (storedUser && storedToken) {
      setUser(storedUser);
      setToken(storedToken);
    }
  }, []);

  const login = async (username, password) => {
    await new Promise(resolve => setTimeout(resolve, 500));
    const user = mockData.users[username];
    if (!user || user.password !== password) {
      return { success: false, error: 'Invalid credentials' };
    }

    const mockToken = 'mock-jwt-token-' + Date.now();
    const userData = {
      id: user.id,
      username: user.username,
      role: user.role,
      name: user.name,
      organization: user.organization,
      portal: user.portal,
      patientId: user.patientId
    };

    setToken(mockToken);
    setUser(userData);
    sessionStorage.setItem('token', mockToken);
    sessionStorage.setItem('user', JSON.stringify(userData));
    return { success: true };
  };

  const logout = () => {
    setToken(null);
    setUser(null);
    sessionStorage.removeItem('token');
    sessionStorage.removeItem('user');
  };

  return (
    <AuthContext.Provider value={{ user, token, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

const useAuth = () => useContext(AuthContext);

// Mock API Calls
const mockApiCall = async (endpoint, options = {}) => {
  await new Promise(resolve => setTimeout(resolve, 200));
  
  const method = options.method || 'GET';
  const body = options.body ? JSON.parse(options.body) : null;

  if (endpoint.includes('/api/patients') && method === 'GET') {
    const patients = Object.values(mockData.patients);
    return { patients };
  }

  if (endpoint.includes('/api/patients') && method === 'POST') {
    const newPatientId = 'patient-' + Date.now();
    const newPatient = {
      resourceType: 'Patient',
      id: newPatientId,
      ...body,
      healthInfo: []
    };
    mockData.patients[newPatientId] = newPatient;
    mockData.accessLogs[newPatientId] = [];
    mockData.transferRequests[newPatientId] = [];

    // Add audit log entry for patient creation
    const currentUser = JSON.parse(sessionStorage.getItem('user') || '{}');
    mockData.accessLogs[newPatientId].unshift({
      id: 'log-create-' + Date.now(),
      timestamp: new Date().toISOString(),
      user: currentUser.name,
      action: 'Patient Record Created',
      purpose: `New patient registered: ${body.name[0].given[0]} ${body.name[0].family}`,
      organization: currentUser.organization,
      portal: currentUser.portal
    });

    if (body.createUserAccount && body.username && body.password) {
      const newPatientUser = {
        id: body.username,
        username: body.username,
        password: body.password,
        role: 'patient',
        name: `${body.name[0].given[0]} ${body.name[0].family}`,
        patientId: newPatientId,
        portal: 'patient'
      };
      mockData.users[body.username] = newPatientUser;

      // Add audit log entry for patient portal account creation
      mockData.accessLogs[newPatientId].unshift({
        id: 'log-portal-' + Date.now(),
        timestamp: new Date().toISOString(),
        user: currentUser.name,
        action: 'Patient Portal Account Created',
        purpose: `Portal access enabled for patient`,
        organization: currentUser.organization,
        portal: currentUser.portal
      });
    }

    return newPatient;
  }

  if (endpoint.includes('/api/data-transfer') && method === 'POST') {
    const { patientId, targetStaffId, reason, priority, isBasic } = body;
    const user = JSON.parse(sessionStorage.getItem('user'));
    const targetStaff = mockData.users[targetStaffId];

    if (!targetStaff) {
      throw new Error('Target staff not found');
    }

    const newTransferRequest = {
      id: 'transfer-' + Date.now(),
      patientId,
      requestingUser: user.name,
      requestingUserId: user.id,
      requestingOrganization: user.organization,
      requestingPortal: user.portal,
      targetStaff: targetStaff.name,
      targetStaffId,
      targetOrganization: targetStaff.organization,
      targetPortal: targetStaff.portal,
      reason,
      status: 'pending',
      requestedAt: new Date().toISOString(),
      priority: priority || 'medium',
      isBasic: isBasic || false
    };

    if (!mockData.transferRequests[patientId]) {
      mockData.transferRequests[patientId] = [];
    }
    mockData.transferRequests[patientId].push(newTransferRequest);

    mockData.accessLogs[patientId].unshift({
      id: 'log-transfer-req-' + Date.now(),
      timestamp: new Date().toISOString(),
      user: user.name,
      action: 'Data Access Requested',
      purpose: `${user.name} requested access for: ${reason}`,
      organization: `${user.organization} → ${targetStaff.organization}`,
      portal: user.portal
    });

    return newTransferRequest;
  }

  if (endpoint.includes('/api/data-transfer/') && method === 'PATCH') {
    const requestId = endpoint.split('/').pop();
    const { status, response } = body;

    Object.keys(mockData.transferRequests).forEach(patientId => {
      const requests = mockData.transferRequests[patientId];
      const request = requests.find(r => r.id === requestId);
      if (request) {
        request.status = status;
        request.response = response;
        request.respondedAt = new Date().toISOString();

        // Add audit log entry for approval/denial
        mockData.accessLogs[patientId].unshift({
          id: 'log-response-' + Date.now(),
          timestamp: new Date().toISOString(),
          user: 'Patient',
          action: status === 'approved' ? 'Data Access Approved' : 'Data Access Denied',
          purpose: `Patient ${status} access request from ${request.targetStaff}`,
          organization: `Patient Decision → ${request.targetOrganization}`,
          portal: 'patient'
        });

        if (status === 'approved') {
          // Additional entry for successful access grant
          mockData.accessLogs[patientId].unshift({
            id: 'log-access-granted-' + Date.now(),
            timestamp: new Date().toISOString(),
            user: request.targetStaff,
            action: 'Data Access Granted',
            purpose: `Full medical data access granted for: ${request.reason}`,
            organization: `${request.requestingOrganization} ↔ ${request.targetOrganization}`,
            portal: 'cross-portal'
          });
        }
      }
    });

    return { success: true, status, response };
  }

  if (endpoint.includes('/api/patient/access-log/')) {
    const patientId = endpoint.split('/').pop();
    const logs = mockData.accessLogs[patientId] || [];
    return { patientId, totalAccesses: logs.length, accesses: logs };
  }

  if (endpoint.includes('/fhir/Patient/')) {
    const patientId = endpoint.split('/').pop();
    return mockData.patients[patientId] || null;
  }

  if (endpoint.includes('/api/health-info') && method === 'POST') {
    const { patientId, ...healthData } = body;
    const user = JSON.parse(sessionStorage.getItem('user'));

    if (!mockData.patients[patientId].healthInfo) {
      mockData.patients[patientId].healthInfo = [];
    }

    const newHealth = {
      id: 'health-' + Date.now(),
      ...healthData,
      enteredBy: user.name,
      timestamp: new Date().toISOString()
    };

    mockData.patients[patientId].healthInfo.unshift(newHealth);

    if (!mockData.accessLogs[patientId]) {
      mockData.accessLogs[patientId] = [];
    }

    mockData.accessLogs[patientId].unshift({
      id: 'log-health-' + Date.now(),
      timestamp: new Date().toISOString(),
      user: user.name,
      action: 'Health Information Added',
      purpose: 'Medical Record Update',
      organization: user.organization,
      portal: user.portal
    });

    return newHealth;
  }

  if (endpoint.includes('/api/health-info') && method === 'GET') {
    const urlParams = new URLSearchParams(endpoint.split('?')[1]);
    const patientId = urlParams.get('patientId');
    const healthInfo = mockData.patients[patientId]?.healthInfo || [];
    return { healthInfo };
  }

  if (endpoint === '/api/user/credentials' && method === 'PATCH') {
    const { userId, oldPassword, newPassword } = body;
    const user = mockData.users[userId];

    if (!user) {
      throw new Error('User not found');
    }

    if (user.password !== oldPassword) {
      throw new Error('Old password incorrect');
    }

    user.password = newPassword;
    return { success: true, message: 'Password updated successfully' };
  }
};

// Login Component
const Login = () => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  const { login } = useAuth();

  const handleLogin = async () => {
    if (!username.trim() || !password.trim()) return;

    setLoading(true);
    setError('');

    const result = await login(username, password);
    if (!result.success) {
      setError(result.error);
    }
    setLoading(false);
  };

  return (
    <div className="min-h-screen bg-gray-50 flex items-center justify-center p-6">
      <div className="max-w-md w-full bg-white rounded-lg shadow-lg p-8">
        <div className="text-center mb-8">
          <Building2 className="w-12 h-12 mx-auto mb-4 text-blue-600" />
          <h1 className="text-2xl font-bold text-gray-900">Healthcare System</h1>
          <p className="text-gray-600 mt-2">Login to access patient records</p>
        </div>

        <div className="space-y-4">
          <div>
            <div className="flex items-center p-2 border rounded">
              <User className="w-5 h-5 text-gray-400 mr-2" />
              <input
                type="text"
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                placeholder="Username"
                className="flex-1 outline-none"
                onKeyPress={(e) => e.key === 'Enter' && handleLogin()}
              />
            </div>
          </div>

          <div>
            <div className="flex items-center p-2 border rounded">
              <span className="text-gray-400 mr-2">••••••••••</span>
              <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Password"
                className="flex-1 outline-none"
                onKeyPress={(e) => e.key === 'Enter' && handleLogin()}
              />
            </div>
          </div>

          {error && (
            <div className="p-3 bg-red-50 border border-red-200 rounded text-red-700 text-sm">
              {error}
            </div>
          )}

          <button
            onClick={handleLogin}
            disabled={loading || !username.trim() || !password.trim()}
            className="w-full p-3 bg-blue-600 text-white rounded hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {loading ? 'Signing in...' : 'Sign In'}
          </button>
        </div>
      </div>
    </div>
  );
};

// Change Password Component
const ChangePassword = () => {
  const { user } = useAuth();
  const [oldPassword, setOldPassword] = useState('');
  const [newPassword, setNewPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [error, setError] = useState('');
  const [success, setSuccess] = useState('');
  const [passwordErrors, setPasswordErrors] = useState([]);

  const handlePasswordChange = (password) => {
    setNewPassword(password);
    const errors = validatePassword(password);
    setPasswordErrors(errors);
  };

  const handleChange = async () => {
    setError('');
    setSuccess('');

    const validationErrors = validatePassword(newPassword);
    if (validationErrors.length > 0) {
      setError('Password does not meet security requirements');
      return;
    }

    if (newPassword !== confirmPassword) {
      setError('New passwords do not match');
      return;
    }

    try {
      const response = await mockApiCall('/api/user/credentials', {
        method: 'PATCH',
        body: JSON.stringify({
          userId: user.username,
          oldPassword,
          newPassword
        })
      });

      if (response.success) {
        setSuccess('Password changed successfully. Please login again for security.');
        setOldPassword('');
        setNewPassword('');
        setConfirmPassword('');
        setPasswordErrors([]);
      }
    } catch (err) {
      setError(err.message || 'Failed to change password');
    }
  };

  return (
    <div className="mb-6 p-4 bg-white rounded shadow">
      <h3 className="text-lg font-semibold mb-4">Change Password</h3>
      <div className="space-y-4">
        <div>
          <div className="flex items-center p-2 border rounded">
            <span className="text-gray-400 mr-2">•••••••••••••</span>
            <input
              type="password"
              value={oldPassword}
              onChange={(e) => setOldPassword(e.target.value)}
              placeholder="Current Password"
              className="flex-1 outline-none"
            />
          </div>
        </div>

        <div>
          <div className="flex items-center p-2 border rounded">
            <span className="text-gray-400 mr-2">•••••••••••••</span>
            <input
              type="password"
              value={newPassword}
              onChange={(e) => handlePasswordChange(e.target.value)}
              placeholder="New Password"
              className="flex-1 outline-none"
            />
          </div>
          {passwordErrors.length > 0 && (
            <div className="mt-2 p-2 bg-red-50 border border-red-200 rounded text-sm text-red-700">
              <strong>Password Requirements:</strong>
              <ul className="mt-1 list-disc list-inside">
                {passwordErrors.map((error, index) => (
                  <li key={index}>• {error}</li>
                ))}
              </ul>
            </div>
          )}
          {newPassword && passwordErrors.length === 0 && (
            <div className="mt-2 p-2 bg-green-50 border border-green-200 rounded text-sm text-green-700">
              ✓ Password meets all security requirements
            </div>
          )}
        </div>

        <div>
          <div className="flex items-center p-2 border rounded">
            <span className="text-gray-400 mr-2">•••••••••••••••••</span>
            <input
              type="password"
              value={confirmPassword}
              onChange={(e) => setConfirmPassword(e.target.value)}
              placeholder="Confirm New Password"
              className="flex-1 outline-none"
            />
          </div>
        </div>

        {error && (
          <div className="p-2 bg-red-50 border border-red-200 rounded text-red-700 text-sm">
            {error}
          </div>
        )}

        {success && (
          <div className="p-2 bg-green-50 border border-green-200 rounded text-green-700 text-sm">
            {success}
          </div>
        )}

        <button
          onClick={handleChange}
          disabled={passwordErrors.length > 0 || !newPassword || !confirmPassword || !oldPassword}
          className="w-full p-2 bg-blue-500 text-white rounded disabled:opacity-50 disabled:cursor-not-allowed"
        >
          Update Password
        </button>
      </div>
    </div>
  );
};

// Health Information Entry
const HealthInformationEntry = ({ patientId, onSuccess }) => {
  const [type, setType] = useState('vital-signs');
  const [category, setCategory] = useState('');
  const [value, setValue] = useState('');
  const [notes, setNotes] = useState('');
  const [showForm, setShowForm] = useState(false);

  const handleAdd = async () => {
    try {
      const healthData = { type, category, value, notes };
      await mockApiCall('/api/health-info', {
        method: 'POST',
        body: JSON.stringify({ patientId, ...healthData })
      });

      setShowForm(false);
      setType('vital-signs');
      setCategory('');
      setValue('');
      setNotes('');
      if (onSuccess) onSuccess();
    } catch (error) {
      console.error('Failed to add health info:', error);
    }
  };

  return (
    <div className="p-4 bg-white rounded shadow">
      <div className="flex justify-between items-center mb-4">
        <h3 className="text-lg font-semibold">Health Information Entry</h3>
        <button
          onClick={() => setShowForm(!showForm)}
          className="p-2 bg-blue-500 text-white rounded"
        >
          {showForm ? 'Cancel' : 'Add Info'}
        </button>
      </div>

      {showForm && (
        <div className="space-y-4">
          <select
            value={type}
            onChange={(e) => setType(e.target.value)}
            className="w-full p-2 border rounded"
          >
            <option value="vital-signs">Vital Signs</option>
          </select>

          <div>
            <div className="flex items-center p-2 border rounded">
              <span className="text-gray-400 mr-2">{category}</span>
              <input
                type="text"
                value={category}
                onChange={(e) => setCategory(e.target.value)}
                placeholder="Category (e.g., Blood Pressure)"
                className="flex-1 outline-none"
              />
            </div>
          </div>

          <div>
            <div className="flex items-center p-2 border rounded">
              <span className="text-gray-400 mr-2">{value}</span>
              <input
                type="text"
                value={value}
                onChange={(e) => setValue(e.target.value)}
                placeholder="Value (e.g., 120/80)"
                className="flex-1 outline-none"
              />
            </div>
          </div>

          <textarea
            value={notes}
            onChange={(e) => setNotes(e.target.value)}
            placeholder="Notes"
            className="w-full p-2 border rounded"
            rows="3"
          />
          
          <button
            onClick={handleAdd}
            className="w-full p-2 bg-green-500 text-white rounded"
          >
            Add
          </button>
        </div>
      )}
    </div>
  );
};

// Patient Management
const PatientManagement = () => {
  const { user } = useAuth();
  const [patients, setPatients] = useState([]);
  const [showAddForm, setShowAddForm] = useState(false);
  const [successMessage, setSuccessMessage] = useState(null);
  const [newPatient, setNewPatient] = useState({
    name: [{ family: '', given: [''] }],
    gender: 'male',
    birthDate: '',
    telecom: [
      { system: 'email', value: '' },
      { system: 'phone', value: '' }
    ],
    createUserAccount: false,
    username: '',
    password: ''
  });

  useEffect(() => {
    fetchPatients();
  }, []);

  const fetchPatients = async () => {
    try {
      const data = await mockApiCall('/api/patients');
      setPatients(data.patients || []);
    } catch (error) {
      console.error('Failed to fetch patients:', error);
    }
  };

  const addPatient = async () => {
    try {
      const response = await mockApiCall('/api/patients', {
        method: 'POST',
        body: JSON.stringify(newPatient)
      });

      const successMsg = `Patient ${newPatient.name[0].given[0]} ${newPatient.name[0].family} added successfully. You'll need to request access and get patient approval to view their medical data.`;

      setSuccessMessage(successMsg);
      setTimeout(() => setSuccessMessage(null), 8000);
      setShowAddForm(false);
      setNewPatient({
        name: [{ family: '', given: [''] }],
        gender: 'male',
        birthDate: '',
        telecom: [
          { system: 'email', value: '' },
          { system: 'phone', value: '' }
        ],
        createUserAccount: false,
        username: '',
        password: ''
      });
      fetchPatients();
    } catch (error) {
      console.error('Failed to add patient:', error);
    }
  };

  return (
    <div className="space-y-6">
      <div className="flex justify-between">
        <h2 className="text-xl font-bold">Patient Management</h2>
        <button
          onClick={() => setShowAddForm(true)}
          className="flex items-center p-2 bg-blue-500 text-white rounded"
        >
          <UserPlus className="w-4 h-4 mr-2" /> Add New Patient
        </button>
      </div>

      {successMessage && (
        <div className="p-2 bg-green-100 text-green-700 rounded">
          <CheckCircle className="w-4 h-4 inline mr-2" /> {successMessage}
        </div>
      )}

      {showAddForm && (
        <div className="p-4 bg-white rounded shadow">
          <h3 className="text-lg font-semibold mb-4">Add New Patient</h3>
          <div className="mb-4 p-3 bg-amber-50 border-l-4 border-amber-400 text-sm text-amber-700">
            <strong>Important:</strong> After creating a patient, you'll need to request access and wait for patient approval before you can add medical information.
          </div>
          
          <div className="grid grid-cols-2 gap-4">
            <input
              type="text"
              value={newPatient.name[0].given[0]}
              onChange={(e) => setNewPatient({
                ...newPatient,
                name: [{ ...newPatient.name[0], given: [e.target.value] }]
              })}
              placeholder="First Name"
              className="p-2 border rounded"
            />
            <input
              type="text"
              value={newPatient.name[0].family}
              onChange={(e) => setNewPatient({
                ...newPatient,
                name: [{ ...newPatient.name[0], family: e.target.value }]
              })}
              placeholder="Last Name"
              className="p-2 border rounded"
            />
            <input
              type="date"
              value={newPatient.birthDate}
              onChange={(e) => setNewPatient({ ...newPatient, birthDate: e.target.value })}
              className="p-2 border rounded"
            />
            <select
              value={newPatient.gender}
              onChange={(e) => setNewPatient({ ...newPatient, gender: e.target.value })}
              className="p-2 border rounded"
            >
              <option value="male">Male</option>
              <option value="female">Female</option>
              <option value="other">Other</option>
            </select>
            <input
              type="email"
              value={newPatient.telecom[0].value}
              onChange={(e) => setNewPatient({
                ...newPatient,
                telecom: [
                  { system: 'email', value: e.target.value },
                  newPatient.telecom[1]
                ]
              })}
              placeholder="Email"
              className="p-2 border rounded"
            />
            <input
              type="tel"
              value={newPatient.telecom[1].value}
              onChange={(e) => setNewPatient({
                ...newPatient,
                telecom: [
                  newPatient.telecom[0],
                  { system: 'phone', value: e.target.value }
                ]
              })}
              placeholder="Phone"
              className="p-2 border rounded"
            />
            <div className="flex items-center">
              <input
                type="checkbox"
                checked={newPatient.createUserAccount}
                onChange={(e) => setNewPatient({
                  ...newPatient,
                  createUserAccount: e.target.checked
                })}
                className="mr-2"
              />
              <label>Create Portal Account</label>
            </div>
            {newPatient.createUserAccount && (
              <>
                <input
                  type="text"
                  value={newPatient.username}
                  onChange={(e) => setNewPatient({ ...newPatient, username: e.target.value })}
                  placeholder="Username"
                  className="p-2 border rounded"
                />
                <input
                  type="text"
                  value={newPatient.password}
                  onChange={(e) => setNewPatient({ ...newPatient, password: e.target.value })}
                  placeholder="Password"
                  className="p-2 border rounded"
                />
              </>
            )}
          </div>
          <div className="mt-4 flex space-x-2">
            <button onClick={addPatient} className="p-2 bg-blue-500 text-white rounded">Add Patient</button>
            <button onClick={() => setShowAddForm(false)} className="p-2 bg-gray-300 rounded">Cancel</button>
          </div>
        </div>
      )}

      <div className="grid grid-cols-1 gap-4">
        {patients.map((patient) => (
          <div key={patient.id} className="p-4 bg-white rounded shadow">
            <div className="flex justify-between">
              <div>
                <h3 className="font-medium">{patient.name?.[0]?.given?.join(' ')} {patient.name?.[0]?.family}</h3>
                <p className="text-sm text-gray-600">ID: {patient.id}</p>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

// Data Transfer System
const DataTransferSystem = ({ patientId, userRole, userPortal }) => {
  const [transferRequests, setTransferRequests] = useState([]);
  const [loading, setLoading] = useState(true);
  const [showRequestForm, setShowRequestForm] = useState(false);
  const [newTransferRequest, setNewTransferRequest] = useState({
    targetStaffId: '',
    reason: '',
    priority: 'medium'
  });
  const [staffList, setStaffList] = useState([]);
  const [notification, setNotification] = useState(null);

  useEffect(() => {
    if (patientId) {
      fetchTransferRequests();
      let filterCondition;
      if (userRole === 'receptionist') {
        filterCondition = u => u.portal === 'hospital' && (u.role === 'doctor' || u.role === 'nurse');
      } else if (userRole === 'doctor' || userRole === 'clinical') {
        filterCondition = u => ['doctor', 'clinical', 'nurse', 'receptionist'].includes(u.role) && u.id !== JSON.parse(sessionStorage.getItem('user')).id;
      } else {
        filterCondition = u => ['doctor', 'clinical'].includes(u.role) && u.portal !== userPortal;
      }
      setStaffList(Object.values(mockData.users).filter(filterCondition));
    }
  }, [patientId, userPortal, userRole]);

  const fetchTransferRequests = async () => {
    try {
      const requests = mockData.transferRequests[patientId] || [];
      setTransferRequests(requests);
    } catch (error) {
      console.error('Failed to fetch transfer requests:', error);
    } finally {
      setLoading(false);
    }
  };

  const createTransferRequest = async () => {
    if (!newTransferRequest.targetStaffId || !newTransferRequest.reason.trim()) return;
    try {
      const isBasic = userRole === 'receptionist';
      const response = await mockApiCall('/api/data-transfer', {
        method: 'POST',
        body: JSON.stringify({ patientId, ...newTransferRequest, isBasic })
      });
      setShowRequestForm(false);
      setNewTransferRequest({ targetStaffId: '', reason: '', priority: 'medium' });
      setNotification({ type: 'success', message: `Data sharing request sent. Waiting for patient approval.` });
      setTimeout(() => setNotification(null), 5000);
      fetchTransferRequests();
    } catch (error) {
      console.error('Failed to create transfer request:', error);
      setNotification({ type: 'error', message: 'Failed to send request' });
      setTimeout(() => setNotification(null), 5000);
    }
  };

  const respondToTransferRequest = async (requestId, status, response = '') => {
    try {
      await mockApiCall(`/api/data-transfer/${requestId}`, {
        method: 'PATCH',
        body: JSON.stringify({ status, response })
      });
      setNotification({
        type: status === 'approved' ? 'success' : 'info',
        message: `Request ${status}.`
      });
      setTimeout(() => setNotification(null), 5000);
      fetchTransferRequests();
    } catch (error) {
      console.error('Failed to respond to transfer request:', error);
    }
  };

  if (!patientId) return null;

  return (
    <div className="p-4 bg-white rounded shadow">
      <div className="flex justify-between mb-4">
        <h3 className="text-lg font-semibold">{userRole === 'receptionist' ? 'Share Basic Data' : 'Data Transfer & Sharing'}</h3>
        {(userRole === 'doctor' || userRole === 'clinical' || userRole === 'receptionist') && (
          <button onClick={() => setShowRequestForm(!showRequestForm)} className="p-2 bg-blue-500 text-white rounded">
            {showRequestForm ? 'Cancel' : userRole === 'receptionist' ? 'Share Basic Data' : 'Share Data'}
          </button>
        )}
      </div>

      {notification && (
        <div className={`p-2 rounded mb-4 ${notification.type === 'success' ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700'}`}>
          <CheckCircle className="w-4 h-4 inline mr-2" /> {notification.message}
        </div>
      )}

      {showRequestForm && (userRole === 'doctor' || userRole === 'clinical' || userRole === 'receptionist') && (
        <div className="mb-4 p-4 bg-gray-50 rounded">
          <h4 className="font-medium mb-2">{userRole === 'receptionist' ? 'Share Basic Patient Data' : 'Share Patient Data with Staff'}</h4>
          <div className="mb-3 p-2 bg-blue-50 border-l-4 border-blue-400 text-sm text-blue-700">
            <strong>Important:</strong> All data access requires patient approval, including doctors who created the patient record.
          </div>
          <select
            value={newTransferRequest.targetStaffId}
            onChange={(e) => setNewTransferRequest({ ...newTransferRequest, targetStaffId: e.target.value })}
            className="w-full p-2 border rounded mb-2"
          >
            <option value="">Select Staff</option>
            {staffList.map(staff => (
              <option key={staff.id} value={staff.id}>
                {staff.name} - {staff.role.charAt(0).toUpperCase() + staff.role.slice(1)} - {staff.organization}
              </option>
            ))}
          </select>
          <select
            value={newTransferRequest.priority}
            onChange={(e) => setNewTransferRequest({ ...newTransferRequest, priority: e.target.value })}
            className="w-full p-2 border rounded mb-2"
          >
            <option value="medium">Medium</option>
            <option value="high">High</option>
          </select>
          <textarea
            value={newTransferRequest.reason}
            onChange={(e) => setNewTransferRequest({ ...newTransferRequest, reason: e.target.value })}
            placeholder="Reason for data sharing/transfer"
            className="w-full p-2 border rounded mb-2"
            rows="3"
          />
          <div className="flex space-x-2">
            <button
              onClick={createTransferRequest}
              disabled={!newTransferRequest.targetStaffId || !newTransferRequest.reason.trim()}
              className="p-2 bg-blue-500 text-white rounded disabled:opacity-50"
            >
              Send Request
            </button>
            <button onClick={() => setShowRequestForm(false)} className="p-2 bg-gray-300 rounded">Cancel</button>
          </div>
        </div>
      )}

      {userRole === 'patient' && transferRequests.filter(req => req.status === 'pending').length > 0 && (
        <div className="mb-4">
          <h4 className="font-medium mb-2">Pending Data Sharing Requests</h4>
          {transferRequests.filter(req => req.status === 'pending').map((request) => (
            <div key={request.id} className="p-4 bg-orange-50 rounded border mb-2">
              <p><strong>Type:</strong> {request.isBasic ? 'Basic Data Share' : 'Data Transfer'}</p>
              <p><strong>From:</strong> {request.requestingOrganization}</p>
              <p><strong>To:</strong> {request.targetStaff} ({request.targetOrganization})</p>
              <p><strong>Reason:</strong> {request.reason}</p>
              <p><strong>Priority:</strong> {request.priority.toUpperCase()}</p>
              <p><strong>Requested:</strong> {new Date(request.requestedAt).toLocaleString()}</p>
              <div className="mt-2 flex space-x-2">
                <button
                  onClick={() => respondToTransferRequest(request.id, 'approved', 'Approved by patient')}
                  className="p-2 bg-green-500 text-white rounded"
                >
                  Approve
                </button>
                <button
                  onClick={() => respondToTransferRequest(request.id, 'denied', 'Denied by patient')}
                  className="p-2 bg-red-500 text-white rounded"
                >
                  Deny
                </button>
              </div>
            </div>
          ))}
        </div>
      )}

      {transferRequests.length > 0 && (
        <div>
          <h4 className="font-medium mb-2">Data Sharing History</h4>
          {transferRequests.map((request) => (
            <div key={request.id} className="p-4 bg-gray-50 rounded border mb-2">
              <p><strong>Type:</strong> {request.isBasic ? 'Basic Data Share' : 'Data Transfer'}</p>
              <p><strong>Status:</strong> {request.status.toUpperCase()}</p>
              <p><strong>From:</strong> {request.requestingOrganization}</p>
              <p><strong>To:</strong> {request.targetStaff} ({request.targetOrganization})</p>
              <p><strong>Reason:</strong> {request.reason}</p>
              <p><strong>Requested:</strong> {new Date(request.requestedAt).toLocaleString()}</p>
              {request.respondedAt && <p><strong>Responded:</strong> {new Date(request.respondedAt).toLocaleString()}</p>}
            </div>
          ))}
        </div>
      )}
    </div>
  );
};

// Patient Search for Access Requests
const PatientSearch = ({ user }) => {
  const [searchQuery, setSearchQuery] = useState('');
  const [searchResults, setSearchResults] = useState([]);
  const [showSearch, setShowSearch] = useState(false);
  const [requesting, setRequesting] = useState(null);
  const [notification, setNotification] = useState(null);

  const searchPatients = async () => {
    if (!searchQuery.trim()) return;

    try {
      const data = await mockApiCall('/api/patients');
      const allPatients = data.patients || [];

      const filtered = allPatients.filter(patient => {
        const fullName = `${patient.name?.[0]?.given?.join(' ')} ${patient.name?.[0]?.family}`.toLowerCase();
        const patientId = patient.id.toLowerCase();
        const query = searchQuery.toLowerCase();

        return fullName.includes(query) || patientId.includes(query);
      });

      setSearchResults(filtered);
    } catch (error) {
      console.error('Failed to search patients:', error);
    }
  };

  const requestAccess = async (patientId, reason = 'Medical care and treatment') => {
    setRequesting(patientId);
    try {
      const response = await mockApiCall('/api/data-transfer', {
        method: 'POST',
        body: JSON.stringify({
          patientId,
          targetStaffId: user.id || user.username,
          reason,
          priority: 'medium',
          isBasic: false
        })
      });

      setNotification({
        type: 'success',
        message: 'Access request sent to patient for approval!'
      });
      setTimeout(() => setNotification(null), 3000);

      searchPatients();

    } catch (error) {
      console.error('Failed to request access:', error);
      setNotification({
        type: 'error',
        message: 'Failed to send access request'
      });
      setTimeout(() => setNotification(null), 3000);
    } finally {
      setRequesting(null);
    }
  };

  return (
    <div className="mb-6">
      <button
        onClick={() => setShowSearch(!showSearch)}
        className="flex items-center p-2 bg-green-500 text-white rounded mb-4"
      >
        <User className="w-4 h-4 mr-2" />
        {showSearch ? 'Cancel Search' : 'Request Access to Patient Data'}
      </button>

      {showSearch && (
        <div className="p-4 bg-white rounded shadow">
          <h3 className="text-lg font-semibold mb-4">Search for Patients to Request Access</h3>
          <div className="mb-3 p-2 bg-amber-50 border border-amber-200 rounded text-sm text-amber-700">
            <strong>Note:</strong> This includes patients you may have created. All medical data access requires patient approval.
          </div>

          {notification && (
            <div className={`mb-4 p-2 rounded ${notification.type === 'success' ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700'}`}>
              {notification.type === 'success' ? <CheckCircle className="w-4 h-4 inline mr-2" /> : <XCircle className="w-4 h-4 inline mr-2" />}
              {notification.message}
            </div>
          )}

          <div className="flex space-x-2 mb-4">
            <input
              type="text"
              value={searchQuery}
              onChange={(e) => setSearchQuery(e.target.value)}
              placeholder="Search by patient name or ID..."
              className="flex-1 p-2 border rounded"
              onKeyPress={(e) => e.key === 'Enter' && searchPatients()}
            />
            <button onClick={searchPatients} className="p-2 bg-blue-500 text-white rounded">
              Search
            </button>
          </div>

          {searchResults.length > 0 && (
            <div className="space-y-2">
              <h4 className="font-medium">Search Results:</h4>
              {searchResults.map((patient) => {
                const requests = mockData.transferRequests[patient.id] || [];
                const userId = user.id || user.username;
                const hasAccess = requests.some(req => req.targetStaffId === userId && req.status === 'approved');
                const hasPendingRequest = requests.some(req => req.targetStaffId === userId && req.status === 'pending');

                return (
                  <div key={patient.id} className="p-3 bg-gray-50 rounded border flex justify-between items-center">
                    <div>
                      <h4 className="font-medium">{patient.name?.[0]?.given?.join(' ')} {patient.name?.[0]?.family}</h4>
                      <p className="text-sm text-gray-600">ID: {patient.id}</p>
                    </div>
                    <div className="flex space-x-2">
                      {hasAccess ? (
                        <span className="px-3 py-1 bg-green-100 text-green-700 rounded text-sm">
                          <CheckCircle className="w-4 h-4 inline mr-1" />
                          Access Approved
                        </span>
                      ) : hasPendingRequest ? (
                        <span className="px-3 py-1 bg-yellow-100 text-yellow-700 rounded text-sm">
                          <Clock className="w-4 h-4 inline mr-1" />
                          Request Pending
                        </span>
                      ) : (
                        <button
                          onClick={() => requestAccess(patient.id)}
                          disabled={requesting === patient.id}
                          className="px-3 py-1 bg-blue-500 text-white rounded text-sm hover:bg-blue-600 disabled:opacity-50"
                        >
                          {requesting === patient.id ? 'Requesting...' : 'Request Access'}
                        </button>
                      )}
                    </div>
                  </div>
                );
              })}
            </div>
          )}
        </div>
      )}
    </div>
  );
};

// Pending Requests Dashboard for Patients
const PendingRequestsDashboard = ({ user }) => {
  const [allPendingRequests, setAllPendingRequests] = useState([]);
  const [notification, setNotification] = useState(null);

  useEffect(() => {
    const findPendingRequests = () => {
      const pending = [];

      Object.values(mockData.patients).forEach(patient => {
        const requests = mockData.transferRequests[patient.id] || [];
        const pendingForThisPatient = requests.filter(req => req.status === 'pending');

        const belongsToUser =
          (user.patientId && user.patientId === patient.id) ||
          (patient.name?.[0]?.given?.[0]?.toLowerCase().includes(user.name.split(' ')[0].toLowerCase()) &&
           patient.name?.[0]?.family?.toLowerCase().includes(user.name.split(' ')[1]?.toLowerCase())) ||
          (user.username === 'patient001' && patient.name?.[0]?.given?.[0] === 'John');

        if (belongsToUser) {
          pendingForThisPatient.forEach(req => {
            pending.push({
              ...req,
              patientName: `${patient.name?.[0]?.given?.join(' ')} ${patient.name?.[0]?.family}`,
              patientId: patient.id
            });
          });
        }
      });

      setAllPendingRequests(pending);
    };

    findPendingRequests();
    const interval = setInterval(findPendingRequests, 2000);
    return () => clearInterval(interval);
  }, [user]);

  const handleApproval = async (request, status) => {
    try {
      await mockApiCall(`/api/data-transfer/${request.id}`, {
        method: 'PATCH',
        body: JSON.stringify({ status, response: `${status === 'approved' ? 'Approved' : 'Denied'} by patient` })
      });

      setNotification({
        type: status === 'approved' ? 'success' : 'info',
        message: `Access request ${status} successfully. ${status === 'approved' ? 'Healthcare provider can now access your medical data.' : ''}`
      });

      setTimeout(() => setNotification(null), 4000);
      setAllPendingRequests(prev => prev.filter(r => r.id !== request.id));

    } catch (error) {
      console.error('Failed to respond to request:', error);
    }
  };

  return (
    <div className="p-4 bg-white rounded shadow">
      <h3 className="text-lg font-semibold mb-4">Data Access Requests</h3>

      {notification && (
        <div className={`mb-4 p-3 rounded ${notification.type === 'success' ? 'bg-green-100 text-green-700' : 'bg-blue-100 text-blue-700'}`}>
          <CheckCircle className="w-4 h-4 inline mr-2" /> {notification.message}
        </div>
      )}

      {allPendingRequests.length === 0 ? (
        <div className="text-center p-4 bg-gray-50 rounded">
          <Clock className="w-8 h-8 mx-auto mb-2 text-gray-400" />
          <p className="text-gray-600">No pending access requests at this time.</p>
          <p className="text-sm text-gray-500 mt-1">Healthcare providers who need access to your medical data will send requests here.</p>
        </div>
      ) : (
        <div className="space-y-4">
          <div className="p-2 bg-orange-50 border border-orange-200 rounded text-sm text-orange-700">
            <strong>⚠️ Action Required:</strong> {allPendingRequests.length} healthcare provider(s) requesting access to your medical data.
          </div>

          {allPendingRequests.map((request) => (
            <div key={request.id} className="p-4 bg-orange-50 rounded border border-orange-200">
              <div className="mb-3">
                <p><strong>Healthcare Provider:</strong> {request.targetStaff}</p>
                <p><strong>Organization:</strong> {request.targetOrganization}</p>
                <p><strong>Patient Record:</strong> {request.patientName}</p>
                <p><strong>Reason for Access:</strong> {request.reason}</p>
                <p><strong>Priority:</strong> {request.priority.toUpperCase()}</p>
                <p><strong>Requested:</strong> {new Date(request.requestedAt).toLocaleString()}</p>
              </div>
              <div className="flex space-x-3">
                <button
                  onClick={() => handleApproval(request, 'approved')}
                  className="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600 flex items-center"
                >
                  <CheckCircle className="w-4 h-4 mr-2" />
                  Approve Access
                </button>
                <button
                  onClick={() => handleApproval(request, 'denied')}
                  className="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 flex items-center"
                >
                  <XCircle className="w-4 h-4 mr-2" />
                  Deny Access
                </button>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
};

// Patient Detail
const PatientDetail = ({ patient, onBack }) => {
  const { user } = useAuth();
  const [healthInfo, setHealthInfo] = useState([]);
  const [loading, setLoading] = useState(true);
  const [accessStatus, setAccessStatus] = useState(null);

  useEffect(() => {
    const checkAccess = () => {
      if (user.role === 'patient' && user.patientId === patient.id) {
        setAccessStatus('owner');
        return true;
      } else if (user.role === 'patient') {
        setAccessStatus('denied');
        return false;
      } else {
        const requests = mockData.transferRequests[patient.id] || [];
        const userId = user.id || user.username;
        const approvedRequest = requests.find(req =>
          req.targetStaffId === userId && req.status === 'approved'
        );

        if (approvedRequest) {
          setAccessStatus('approved');
          return true;
        } else {
          const pendingRequest = requests.find(req =>
            req.targetStaffId === userId && req.status === 'pending'
          );
          setAccessStatus(pendingRequest ? 'pending' : 'no_request');
          return false;
        }
      }
    };

    const hasAccess = checkAccess();

    if (hasAccess) {
      // Log the data access
      if (user.role !== 'patient') {
        mockData.accessLogs[patient.id].unshift({
          id: 'log-view-' + Date.now(),
          timestamp: new Date().toISOString(),
          user: user.name,
          action: 'Patient Data Viewed',
          purpose: 'Medical record access',
          organization: user.organization,
          portal: user.portal
        });
      }

      const fetchHealthInfo = async () => {
        try {
          const data = await mockApiCall(`/api/health-info?patientId=${patient.id}`);
          setHealthInfo(data.healthInfo || []);
        } catch (error) {
          console.error('Failed to fetch health info:', error);
        } finally {
          setLoading(false);
        }
      };
      fetchHealthInfo();
    } else {
      setLoading(false);
    }
  }, [patient.id, user]);

  const handleHealthAdded = async () => {
    const data = await mockApiCall(`/api/health-info?patientId=${patient.id}`);
    setHealthInfo(data.healthInfo || []);
  };

  if (accessStatus === 'denied' || (accessStatus === 'no_request' && user.role !== 'patient')) {
    return (
      <div className="space-y-6">
        <button onClick={onBack} className="text-blue-500">← Back</button>
        <div className="p-6 bg-red-50 border border-red-200 rounded shadow text-center">
          <div className="text-red-600 mb-4">
            <Lock className="w-12 h-12 mx-auto mb-2" />
            <h2 className="text-xl font-bold">Access Denied</h2>
          </div>
          <p className="text-gray-700">
            Access denied. Patient approval required to view medical data.
          </p>
          {user.role !== 'patient' && (
            <div className="mt-4">
              <DataTransferSystem patientId={patient.id} userRole={user.role} userPortal={user.portal} />
            </div>
          )}
        </div>
      </div>
    );
  }

  if (accessStatus === 'pending') {
    return (
      <div className="space-y-6">
        <button onClick={onBack} className="text-blue-500">← Back</button>
        <div className="p-6 bg-yellow-50 border border-yellow-200 rounded shadow text-center">
          <div className="text-yellow-600 mb-4">
            <Clock className="w-12 h-12 mx-auto mb-2" />
            <h2 className="text-xl font-bold">Access Pending</h2>
          </div>
          <p className="text-gray-700">
            Access request pending patient approval.
          </p>
          <div className="mt-4">
            <DataTransferSystem patientId={patient.id} userRole={user.role} userPortal={user.portal} />
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <button onClick={onBack} className="text-blue-500">← Back</button>

      {accessStatus === 'approved' && (
        <div className="p-3 bg-green-50 border border-green-200 rounded text-center">
          <CheckCircle className="w-5 h-5 inline text-green-600 mr-2" />
          <span className="text-green-700 font-medium">Access approved by patient</span>
        </div>
      )}

      <div className="p-4 bg-white rounded shadow">
        <h1 className="text-xl font-bold">{patient.name?.[0]?.given?.join(' ')} {patient.name?.[0]?.family}</h1>
        <p>ID: {patient.id}</p>
        <p>Gender: {patient.gender}</p>
        <p>Birth Date: {patient.birthDate}</p>
        {patient.telecom?.map((t, i) => (
          <p key={i}>{t.system.charAt(0).toUpperCase() + t.system.slice(1)}: {t.value}</p>
        ))}
      </div>

      {(user.role === 'doctor' || user.role === 'clinical') && accessStatus === 'approved' && (
        <HealthInformationEntry patientId={patient.id} onSuccess={handleHealthAdded} />
      )}

      {user.role === 'patient' && accessStatus === 'owner' && (
        <div className="p-4 bg-blue-50 border border-blue-200 rounded">
          <h3 className="text-lg font-semibold mb-2">Your Medical Data</h3>
          <p className="text-sm text-gray-600">Healthcare providers need your approval to add information to your medical record.</p>
        </div>
      )}

      <div className="p-4 bg-white rounded shadow">
        <h3 className="text-lg font-semibold mb-4">Health Information</h3>
        {loading ? (
          <p>Loading...</p>
        ) : healthInfo.length === 0 ? (
          <p>No health information recorded yet.</p>
        ) : (
          <div className="space-y-4">
            {healthInfo.map((info) => (
              <div key={info.id} className="p-4 bg-gray-50 rounded border">
                <p><strong>Type:</strong> {info.type}</p>
                <p><strong>Category:</strong> {info.category}</p>
                <p><strong>Value:</strong> {info.value}</p>
                <p><strong>Notes:</strong> {info.notes}</p>
                <p><strong>Entered by:</strong> {info.enteredBy}</p>
                <p><strong>Date:</strong> {new Date(info.timestamp).toLocaleString()}</p>
              </div>
            ))}
          </div>
        )}
      </div>

      <DataTransferSystem patientId={patient.id} userRole={user.role} userPortal={user.portal} />
    </div>
  );
};

// Audit Log Component
const AuditLog = ({ user }) => {
  const [auditEntries, setAuditEntries] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchAuditEntries = () => {
      const entries = [];

      // For patients, only show their own audit entries
      if (user.role === 'patient') {
        if (user.patientId && mockData.accessLogs[user.patientId]) {
          const patient = mockData.patients[user.patientId];
          const logs = mockData.accessLogs[user.patientId] || [];

          logs.forEach(log => {
            entries.push({
              ...log,
              patientId: user.patientId,
              patientName: patient ? `${patient.name?.[0]?.given?.join(' ')} ${patient.name?.[0]?.family}` : 'Your Record'
            });
          });

          // Also add transfer request activities for this patient
          const requests = mockData.transferRequests[user.patientId] || [];
          requests.forEach(request => {
            entries.push({
              id: `req-${request.id}`,
              timestamp: request.requestedAt,
              user: request.requestingUser,
              action: 'Data Access Requested',
              purpose: request.reason,
              organization: `${request.requestingOrganization} → ${request.targetOrganization}`,
              portal: request.requestingPortal,
              patientId: user.patientId,
              patientName: 'Your Record',
              targetStaff: request.targetStaff,
              status: request.status,
              priority: request.priority
            });

            if (request.respondedAt) {
              entries.push({
                id: `resp-${request.id}`,
                timestamp: request.respondedAt,
                user: 'You (Patient)',
                action: `Access Request ${request.status.charAt(0).toUpperCase() + request.status.slice(1)}`,
                purpose: request.response || `Request ${request.status}`,
                organization: `Your Decision → ${request.targetStaff}`,
                portal: 'patient',
                patientId: user.patientId,
                patientName: 'Your Record',
                targetStaff: request.targetStaff,
                status: request.status,
                priority: request.priority
              });
            }
          });
        }
      } else {
        // For staff, show all audit entries across all patients
        Object.keys(mockData.accessLogs).forEach(patientId => {
          const patient = mockData.patients[patientId];
          const logs = mockData.accessLogs[patientId] || [];

          logs.forEach(log => {
            entries.push({
              ...log,
              patientId,
              patientName: patient ? `${patient.name?.[0]?.given?.join(' ')} ${patient.name?.[0]?.family}` : 'Unknown Patient'
            });
          });
        });

        // Also collect transfer request activities
        Object.keys(mockData.transferRequests).forEach(patientId => {
          const patient = mockData.patients[patientId];
          const requests = mockData.transferRequests[patientId] || [];

          requests.forEach(request => {
            entries.push({
              id: `req-${request.id}`,
              timestamp: request.requestedAt,
              user: request.requestingUser,
              action: 'Data Access Requested',
              purpose: request.reason,
              organization: `${request.requestingOrganization} → ${request.targetOrganization}`,
              portal: request.requestingPortal,
              patientId,
              patientName: patient ? `${patient.name?.[0]?.given?.join(' ')} ${patient.name?.[0]?.family}` : 'Unknown Patient',
              targetStaff: request.targetStaff,
              status: request.status,
              priority: request.priority
            });

            // Add approval/denial entries
            if (request.respondedAt) {
              entries.push({
                id: `resp-${request.id}`,
                timestamp: request.respondedAt,
                user: 'Patient',
                action: `Access Request ${request.status.charAt(0).toUpperCase() + request.status.slice(1)}`,
                purpose: request.response || `Request ${request.status}`,
                organization: `Patient Decision → ${request.targetStaff}`,
                portal: 'patient',
                patientId,
                patientName: patient ? `${patient.name?.[0]?.given?.join(' ')} ${patient.name?.[0]?.family}` : 'Unknown Patient',
                targetStaff: request.targetStaff,
                status: request.status,
                priority: request.priority
              });
            }
          });
        });
      }

      // Sort by timestamp (newest first)
      entries.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

      setAuditEntries(entries);
      setLoading(false);
    };

    fetchAuditEntries();
    // Refresh every 3 seconds to catch new activities
    const interval = setInterval(fetchAuditEntries, 3000);
    return () => clearInterval(interval);
  }, [user]);

  const getStatusColor = (action, status) => {
    if (action.includes('Approved') || action.includes('Granted')) return 'text-green-600';
    if (action.includes('Denied')) return 'text-red-600';
    if (action.includes('Requested')) return 'text-blue-600';
    if (action.includes('Added')) return 'text-purple-600';
    return 'text-gray-600';
  };

  const getStatusIcon = (action) => {
    if (action.includes('Approved') || action.includes('Granted')) return <CheckCircle className="w-4 h-4" />;
    if (action.includes('Denied')) return <XCircle className="w-4 h-4" />;
    if (action.includes('Requested')) return <Clock className="w-4 h-4" />;
    if (action.includes('Added')) return <FileText className="w-4 h-4" />;
    return <Eye className="w-4 h-4" />;
  };

  if (loading) {
    return (
      <div className="p-4 bg-white rounded shadow">
        <h3 className="text-lg font-semibold mb-4">
          {user.role === 'patient' ? 'My Data Access Log' : 'System Audit Log'}
        </h3>
        <p>Loading audit entries...</p>
      </div>
    );
  }

  return (
    <div className="p-4 bg-white rounded shadow">
      <h3 className="text-lg font-semibold mb-4 flex items-center">
        <FileText className="w-5 h-5 mr-2" />
        {user.role === 'patient' ? 'My Data Access Log' : 'System Audit Log'}
        <span className="ml-2 text-sm font-normal text-gray-500">
          ({auditEntries.length} entries)
        </span>
      </h3>

      {auditEntries.length === 0 ? (
        <div className="text-center p-6 bg-gray-50 rounded">
          <FileText className="w-8 h-8 mx-auto mb-2 text-gray-400" />
          <p className="text-gray-600">No audit entries available.</p>
        </div>
      ) : (
        <div className="space-y-3 max-h-96 overflow-y-auto">
          {auditEntries.map((entry, index) => (
            <div key={`${entry.id}-${index}`} className="p-3 bg-gray-50 rounded border-l-4 border-blue-200">
              <div className="flex items-start justify-between">
                <div className="flex items-start space-x-2">
                  <span className={`${getStatusColor(entry.action)} mt-0.5`}>
                    {getStatusIcon(entry.action)}
                  </span>
                  <div className="flex-1">
                    <p className="font-medium text-sm">{entry.action}</p>
                    <p className="text-xs text-gray-600">
                      <strong>User:</strong> {entry.user} |
                      <strong> Patient:</strong> {entry.patientName} |
                      <strong> Time:</strong> {new Date(entry.timestamp).toLocaleString()}
                    </p>
                    {entry.purpose && (
                      <p className="text-xs text-gray-600">
                        <strong>Purpose:</strong> {entry.purpose}
                      </p>
                    )}
                    {entry.organization && (
                      <p className="text-xs text-gray-600">
                        <strong>Flow:</strong> {entry.organization}
                      </p>
                    )}
                    {entry.targetStaff && (
                      <p className="text-xs text-gray-600">
                        <strong>Target Staff:</strong> {entry.targetStaff}
                        {entry.priority && ` | Priority: ${entry.priority.toUpperCase()}`}
                      </p>
                    )}
                  </div>
                </div>
                {entry.status && (
                  <span className={`px-2 py-1 text-xs rounded ${
                    entry.status === 'approved' ? 'bg-green-100 text-green-700' :
                    entry.status === 'denied' ? 'bg-red-100 text-red-700' :
                    'bg-yellow-100 text-yellow-700'
                  }`}>
                    {entry.status.toUpperCase()}
                  </span>
                )}
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
};

const Dashboard = () => {
  const { user, logout } = useAuth();
  const [selectedPatient, setSelectedPatient] = useState(null);
  const [patients, setPatients] = useState([]);
  const [activeTab, setActiveTab] = useState('patients');
  const [showProfile, setShowProfile] = useState(false);

  useEffect(() => {
    const fetchPatients = async () => {
      try {
        if (user.role === 'patient' && user.patientId) {
          const data = await mockApiCall(`/fhir/Patient/${user.patientId}`);
          setPatients(data ? [data] : []);
        } else if (user.role === 'receptionist' || user.role === 'doctor' || user.role === 'nurse' || user.role === 'clinical') {
          const data = await mockApiCall('/api/patients');
          const allPatients = data.patients || [];

          const accessiblePatients = allPatients.filter(patient => {
            const requests = mockData.transferRequests[patient.id] || [];
            const userId = user.id || user.username;
            const hasApprovedAccess = requests.some(req =>
              req.targetStaffId === userId && req.status === 'approved'
            );
            return hasApprovedAccess;
          });

          setPatients(accessiblePatients);
        }
      } catch (error) {
        console.error('Failed to fetch patients:', error);
        setPatients([]);
      }
    };
    fetchPatients();

    const interval = setInterval(fetchPatients, 3000);
    return () => clearInterval(interval);
  }, [user]);

  return (
    <div className="min-h-screen bg-gray-50 p-6">
      <div className="flex justify-between mb-6">
        <div className="flex items-center space-x-2">
          <Building2 className="w-6 h-6" />
          <h1 className="text-xl font-bold">Healthcare System</h1>
        </div>
        <div className="flex items-center space-x-2">
          <span className="text-sm text-gray-600">Welcome, {user.name}</span>
          <button onClick={() => setShowProfile(!showProfile)} className="flex items-center p-2 bg-gray-300 rounded">
            <User className="w-4 h-4 mr-2" /> Profile
          </button>
          <button onClick={logout} className="flex items-center p-2 bg-red-500 text-white rounded">
            <LogOut className="w-4 h-4 mr-2" /> Logout
          </button>
        </div>
      </div>

      {showProfile && <ChangePassword />}

      {(user.role === 'receptionist' || user.role === 'doctor' || user.role === 'nurse' || user.role === 'clinical') && (
        <div className="mb-4">
          <button
            onClick={() => setActiveTab('patients')}
            className={`mr-2 p-2 ${activeTab === 'patients' ? 'bg-blue-500 text-white' : 'bg-gray-200'} rounded`}
          >
            Patients
          </button>
          {(user.role === 'receptionist' || user.role === 'doctor') && (
            <button
              onClick={() => setActiveTab('management')}
              className={`mr-2 p-2 ${activeTab === 'management' ? 'bg-blue-500 text-white' : 'bg-gray-200'} rounded`}
            >
              Patient Management
            </button>
          )}
          <button
            onClick={() => setActiveTab('audit')}
            className={`p-2 ${activeTab === 'audit' ? 'bg-blue-500 text-white' : 'bg-gray-200'} rounded`}
          >
            Audit Log
          </button>
        </div>
      )}

      {selectedPatient ? (
        <PatientDetail patient={selectedPatient} onBack={() => setSelectedPatient(null)} />
      ) : ((user.role === 'receptionist' || user.role === 'doctor') && activeTab === 'management') ? (
        <PatientManagement />
      ) : activeTab === 'audit' && (user.role === 'receptionist' || user.role === 'doctor' || user.role === 'nurse' || user.role === 'clinical') ? (
        <AuditLog user={user} />
      ) : (
        <div>
          {user.role === 'patient' && (
            <div className="mb-6 space-y-4">
              <PendingRequestsDashboard user={user} />
              <AuditLog user={user} />
            </div>
          )}

          {(user.role === 'doctor' || user.role === 'clinical' || user.role === 'nurse') && (
            <PatientSearch user={user} />
          )}

          <div className="flex justify-between items-center mb-4">
            <h2 className="text-xl font-bold">My Patients</h2>
          </div>
          {patients.length === 0 ? (
            <div className="p-6 bg-blue-50 border border-blue-200 rounded text-center">
              <div className="text-blue-600 mb-4">
                <User className="w-12 h-12 mx-auto mb-2" />
                <h3 className="text-lg font-bold">No Patient Access</h3>
              </div>
              <p className="text-gray-700">
                You don't have access to any patient data yet.
                Use "Request Access to Patient Data" above to request access to patients (including ones you may have created).
              </p>
            </div>
          ) : (
            <div className="grid grid-cols-1 gap-4">
              {patients.map((patient) => (
                <div key={patient.id} className="p-4 bg-white rounded shadow flex justify-between items-center">
                  <div>
                    <h3 className="font-medium">{patient.name?.[0]?.given?.join(' ')} {patient.name?.[0]?.family}</h3>
                    <p className="text-sm text-gray-600">ID: {patient.id}</p>
                    <p className="text-xs text-green-600 flex items-center mt-1">
                      <CheckCircle className="w-3 h-3 mr-1" />
                      Access approved
                    </p>
                  </div>
                  <button onClick={() => setSelectedPatient(patient)} className="p-2 bg-blue-500 text-white rounded">
                    View
                  </button>
                </div>
              ))}
            </div>
          )}
        </div>
      )}
    </div>
  );
};

// App
const App = () => {
  return (
    <AuthProvider>
      <AppContent />
    </AuthProvider>
  );
};

const AppContent = () => {
  const { user } = useAuth();
  return user ? <Dashboard /> : <Login />;
};

export default App;

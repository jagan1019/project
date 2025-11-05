npx create-react-app placement-interaction-system
cd placement-interaction-system
npm install @mui/material @emotion/react @emotion/styled react-router-dom recharts
src/
  components/
    Dashboard.js
    PlacementTable.js
    Header.js
  App.js
  index.js
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
import React from 'react';
import { Routes, Route } from 'react-router-dom';
import Dashboard from './components/Dashboard';
import Header from './components/Header';

const App = () => {
  return (
    <>
      <Header />
      <Routes>
        <Route path="/" element={<Dashboard />} />
        {/* Additional routes can be added here */}
      </Routes>
    </>
  );
};
import React from 'react';
import { AppBar, Toolbar, Typography } from '@mui/material';

const Header = () => (
  <AppBar position="static">
    <Toolbar>
      <Typography variant="h6" component="div">
        Placement Interaction System
      </Typography>
    </Toolbar>
  </AppBar>
);

export default Header;
import React from 'react';
import { Container, Grid, Paper, Typography } from '@mui/material';
import PlacementTable from './PlacementTable';
import { PieChart, Pie, Cell, Tooltip, ResponsiveContainer } from 'recharts';

const data = [
  { name: 'Tech', value: 400 },
  { name: 'Manufacturing', value: 300 },
  { name: 'Finance', value: 300 },
  { name: 'Others', value: 200 },
];

const COLORS = ['#0088FE', '#00C49F', '#FFBB28', '#FF8042'];

const Dashboard = () => (
  <Container maxWidth="lg" sx={{ mt: 4 }}>
    <Typography variant="h4" gutterBottom>
      Dashboard
    </Typography>
    <Grid container spacing={4}>
      {/* Pie Chart Example */}
      <Grid item xs={12} md={6}>
        <Paper sx={{ p: 2 }}>
          <Typography variant="h6" gutterBottom>
            Company Type Breakdown
          </Typography>
          <ResponsiveContainer width="100%" height={250}>
            <PieChart>
              <Pie
                data={data}
                cx="50%"
                cy="50%"
                labelLine={false}
                outerRadius={80}
                fill="#8884d8"
                dataKey="value"
                label={({ name, percent }) => `${name}: ${(percent * 100).toFixed(0)}%`}
              >
                {data.map((entry, index) => (
                  <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                ))}
              </Pie>
              <Tooltip />
            </PieChart>
          </ResponsiveContainer>
        </Paper>
      </Grid>

      {/* Placement Records Table */}
      <Grid item xs={12}>
        <Paper sx={{ p: 2 }}>
          <Typography variant="h6" gutterBottom>
            Recent Placement Records
          </Typography>
          <PlacementTable />
        </Paper>
      </Grid>
    </Grid>
  </Container>
);

export default Dashboard;
import React from 'react';
import { Table, TableHead, TableBody, TableRow, TableCell } from '@mui/material';

const rows = [
  { id: 1, student: 'John Doe', company: 'Tech Corp', status: 'Placed', package: '10 LPA' },
  { id: 2, student: 'Jane Smith', company: 'Fintech Ltd', status: 'Interviewing', package: '8 LPA' },
  { id: 3, student: 'Alex Johnson', company: 'Manufacturing Inc', status: 'Pending', package: '-' },
];

const PlacementTable = () => (
  <Table>
    <TableHead>
      <TableRow>
        <TableCell>Student Name</TableCell>
        <TableCell>Company</TableCell>
        <TableCell>Status</TableCell>
        <TableCell>Package</TableCell>
      </TableRow>
    </TableHead>
    <TableBody>
      {rows.map((row) => (
        <TableRow key={row.id}>
          <TableCell>{row.student}</TableCell>
          <TableCell>{row.company}</TableCell>
          <TableCell>{row.status}</TableCell>
          <TableCell>{row.package}</TableCell>
        </TableRow>
      ))}
    </TableBody>
  </Table>
);

export default PlacementTable;

export default App;


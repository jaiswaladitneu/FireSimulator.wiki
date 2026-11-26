
# FireSimulator — User Manual

**CSYE 7230 | Fireforce6 | Team A**

**Team Members:** Aditi Jaiswal and Mohammad Adnaan Mansuri

## 1. Introduction

FireSimulator is the fire-modeling component of the Fireforce6 wildfire-response system. It provides an interactive 3D incident command center for simulating fire spread, monitoring population safety, prioritizing emergency responses, and dispatching firefighting crews.

The application also provides an Admin Dashboard for analyzing historical incidents and comparing simulation outcomes.

The application is intended for educational and training purposes. Casualty and risk figures are simulation estimates, not real-world predictions.

## 2. System Requirements

- Python 3.11 or later
- Node.js 22.12 or later within the Node 22 release line
- npm
- Docker and Docker Compose (for containerized deployment)
- A modern web browser
- Git

## 3. Installation and Deployment

### 3.1 Clone the Repository

```bash
git clone https://github.com/jaiswaladitneu/FireSimulator.git
cd FireSimulator
```

### 3.2 Run Using Docker

Ensure Docker is running before executing:

```bash
python build.py deploy
```

Open the application:

- Application: http://localhost:8000
- API Documentation: http://localhost:8000/docs

To stop the deployment:

```bash
python build.py stop
```

### 3.3 Run from Source

Open two terminals.

**Terminal 1 — Backend**

```bash
pip install -r requirements.txt
python -m uvicorn api.main:app --reload
```

**Terminal 2 — Frontend**

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173/ in your browser.

## 4. Creating an Incident

1. Open the Command Center.
2. Navigate to the Incident Setup section.
3. Configure the available scenario parameters.
4. Click **Generate town** to generate the simulation environment.
5. Click **Start fire** to begin the incident.
6. Observe how the fire spreads through the town and surrounding terrain.

![Incident Setup](https://github.com/user-attachments/assets/326f88b5-cd90-4309-a00b-219a48e24788)

*Figure 1(a): Incident configuration and town generation.*

![Fire Crew Configuration](https://github.com/user-attachments/assets/6048ebc9-7f82-484c-bd1d-1e64afc942c9)

*Figure 1(b): Fire crew configuration.*

## 5. Command Center

The Command Center provides a live 3D visualization of the simulated town, including buildings, roads, vegetation, fire and smoke.

The dashboard displays:

- Lives at risk
- People requiring rescue
- People in immediate danger
- Evacuated population
- Estimated casualties
- Buildings on fire
- Destroyed buildings
- Area burned
- Incident clock

The Live Status by Area panel provides additional information about hospitals, schools, houses, shops, fuel stations, parks and roads.

![FireSimulator Command Center](https://github.com/user-attachments/assets/ebf9a6e7-3869-4fd8-b776-e4c00166835c)

*Figure 2(a): FireSimulator 3D Incident Command Center.*

![Live Status and Incident Log](https://github.com/user-attachments/assets/7af38888-c5e1-49d6-b0d0-63ca71d8ce1e)

*Figure 2(b): Live status by area and incident log.*

*Figure 2: FireSimulator 3D Incident Command Center displaying fire spread, population safety metrics and emergency response priorities.*

## 6. Simulation Controls

The playback toolbar allows users to control the simulation.

| Control | Description |
| --- | --- |
| Play | Starts or resumes the simulation |
| Pause | Temporarily stops simulation updates |
| Step | Advances the simulation by one tick |
| Reset | Restores the initial scenario state |
| Speed | Changes playback speed between 0.5x and 8x |
| End | Closes the current incident |

A tick represents one discrete simulation step during which the system calculates fire spread and updates the simulation state.

## 7. Emergency Response and Crew Dispatch

The Response Priorities panel ranks threatened locations according to population risk, rescue requirements and infrastructure hazards.

### 7.1 Manual Dispatch

1. Identify a threatened location in the Response Priorities panel.
2. Review its risk level and population information.
3. Click **Dispatch** to assign an available firefighting crew.
4. Monitor crew status in the Fire Crews panel.
5. Observe the suppression response as the simulation progresses.

### 7.2 Automatic Dispatch

1. Locate the **Auto** toggle in the Fire Crews panel.
2. Enable automatic dispatch.
3. The system assigns available crews based on response priorities.
4. Monitor crew availability and incident statistics.

![Emergency Response and Crew Dispatch](https://github.com/user-attachments/assets/ebf9a6e7-3869-4fd8-b776-e4c00166835c)

*Figure 3: Emergency response prioritization and firefighting crew management.*

## 8. Admin Dashboard

Select the **Admin Dashboard** tab from the navigation bar to access incident analytics.

The dashboard provides:

- Historical incident records
- Estimated casualty statistics
- Total evacuated population
- Buildings destroyed
- Total area burned
- Average incident duration
- Incident comparison charts
- Population outcome analysis

Users can filter incidents by time range, incident source and response type.

![FireSimulator Admin Dashboard](https://github.com/user-attachments/assets/5880e817-3e35-43d1-a15a-c02c26fe5262)

*Figure 4: Admin Dashboard displaying historical incident analytics and population outcomes.*

### 8.1 Batch Simulation

1. Open the Admin Dashboard.
2. Select the number of incidents to simulate.
3. Click **Simulate**.
4. Review the generated incident records and updated analytics.

### 8.2 Export Incident Data

1. Open the Admin Dashboard.
2. Apply the desired filters.
3. Click **Export CSV**.
4. Save the exported file for further analysis.

## 9. Troubleshooting

| Problem | Solution |
| --- | --- |
| API appears offline | Ensure the FastAPI backend is running on port 8000 |
| Frontend does not load | Ensure npm dependencies are installed and the Vite server is running |
| Docker deployment fails | Verify that Docker is installed and running |
| Simulation does not advance | Check whether the simulation is paused |
| Crew cannot be dispatched | Check crew availability and incident status |

## 10. Additional Documentation

- GitHub Repository: https://github.com/jaiswaladitneu/FireSimulator
- README: https://github.com/jaiswaladitneu/FireSimulator/blob/main/README.md
- API Reference: https://github.com/jaiswaladitneu/FireSimulator/tree/main/docs/api
- Design Documentation: https://github.com/jaiswaladitneu/FireSimulator/tree/main/docs/design
- CI/CD Pipeline: https://github.com/jaiswaladitneu/FireSimulator/actions

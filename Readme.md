# 🛰️ AWS Dashboard App (Flask + Docker)

This is a simple Python Flask web application that displays basic AWS resources using the `boto3` SDK.  
The app runs in Docker and fetches real-time data about:
- EC2 Instances
- VPCs
- Load Balancers
- AMIs owned by the account

The app is exposed on **port 5001**, and can be run locally or on an EC2 instance.

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/aws-dashboard.git
cd aws-dashboard

2. Add Environment Variables (AWS credentials)

You need to provide valid AWS credentials so the app can access your AWS account.
You can do that using export in your terminal:

export AWS_ACCESS_KEY_ID="EXAMPLE_KEY_ID"
export AWS_SECRET_ACCESS_KEY="EXAMPLE_SECRET_KEY"
export AWS_DEFAULT_REGION="us-east-1"

⚠️ Use your own credentials – the above values are only examples.

3. Build the Docker Image
docker build -t aws-dashboard .

4. Run the Container

If you’ve already exported the credentials:
docker run -p 5001:5001 \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY \
  -e AWS_DEFAULT_REGION \
  aws-dashboard

Or, pass them directly:
docker run -p 5001:5001 \
  -e AWS_ACCESS_KEY_ID="EXAMPLE_KEY_ID" \
  -e AWS_SECRET_ACCESS_KEY="EXAMPLE_SECRET_KEY" \
  -e AWS_DEFAULT_REGION="us-east-1" \
  aws-dashboard

5. View the Application
	•	Local: http://localhost:5001
	•	On EC2: http://:5001

⸻

🧠 About the Project

This app uses boto3 to connect to AWS and retrieve:
	•	Running EC2 instances (Instance ID, Type, State, Public IP)
	•	VPCs (VPC ID, CIDR Block)
	•	Load Balancers (Name, DNS Name)
	•	AMIs owned by the account (AMI ID, Name)

All data is displayed in HTML tables using a simple Flask route (/).

The app.py script handles:
	•	AWS client setup
	•	HTML rendering via render_template_string
	•	Error handling for missing credentials or invalid IAM permissions

⸻

🛡️ Security Note
	•	Do NOT commit your real AWS credentials to GitHub.
	•	Always use dummy values in README.md, examples, and screenshots.
	•	In production, consider using IAM Roles, Secrets Manager, or an .env file (with --env-file).

⸻

🧩 Optional Improvements

Want to take this project to the next level?
	•	Add filters (e.g. show only running instances)
	•	Add Bootstrap/Tailwind for a better UI
	•	Separate frontend/backend
	•	Deploy on ECS or use Docker Compose with Nginx
	•	Add authentication (e.g. basic login page)
	•	Add charts using Chart.js for visual summary

⸻

✅ Example Output

When running correctly, the dashboard shows tables like:
	•	EC2:
| ID        | State   | Type   | Public IP     |
|———–|———|––––|––––––––|
| i-123abc  | running | t3.micro | 34.12.45.67  |
	•	VPCs:
| VPC ID      | CIDR        |
|———––|———––|
| vpc-789xyz  | 172.31.0.0/16 |

📁 Project Structure
aws-dashboard/
├── app.py                # Main Flask app (entry point)
├── Dockerfile            # Multi-stage Docker build
├── requirements.txt      # Flask + boto3
└── README.md             # You're reading it :)


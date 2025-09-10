# Vercel Monitoring Dashboard

A SOC2-compliant monitoring dashboard for Vercel deployments with automated capacity monitoring, performance tracking, and alerting capabilities.

## 🚀 Features

- 🔍 **Real-time Vercel Metrics**: Monitor deployment performance, build times, and resource usage
- 📊 **Performance Dashboard**: Interactive charts showing historical performance data
- 🚨 **Automated Alerting**: Configurable alerts for performance degradation and capacity issues
- 📋 **SOC2 Evidence Collection**: Automated evidence gathering for compliance audits
- 🔐 **Security-First**: Proper secrets management and secure API handling

## 🛠️ Tech Stack

- **Framework**: Next.js 15.5.3 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **Charts**: Chart.js + react-chartjs-2
- **Icons**: Lucide React
- **HTTP Client**: Axios
- **Date Handling**: date-fns
- **Cloud**: Google Cloud Secret Manager

## 🚀 Getting Started

### Prerequisites

- Node.js 20.0.0 or higher
- A Vercel account with API access
- Google Cloud Service Account (for SOC2 evidence storage)

### Installation

1. **Clone the repository**:
```bash
git clone https://github.com/FortTax/vercel-monitoring-dashboard.git
cd vercel-monitoring-dashboard
```

2. **Install dependencies**:
```bash
npm install
```

3. **Set up environment variables**:
```bash
cp env.example .env.local
```

4. **Configure your environment variables** in `.env.local`:
   - `VERCEL_API_TOKEN`: Get from [Vercel Account Tokens](https://vercel.com/account/tokens)
   - `VERCEL_TEAM_ID`: Found in your Vercel team settings
   - `GOOGLE_APPLICATION_CREDENTIALS_JSON`: GCP service account JSON
   - Other configuration as needed

5. **Run the development server**:
```bash
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) to view the dashboard.

## 🔧 Development

### Scripts

- `npm run dev` - Start development server on port 3001
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript type checking

### Project Structure

```
vercel-monitoring-dashboard/
├── src/
│   ├── app/                    # Next.js app directory
│   │   ├── api/               # API routes
│   │   ├── globals.css        # Global styles
│   │   ├── layout.tsx         # Root layout
│   │   └── page.tsx          # Home page
│   ├── components/            # React components
│   ├── lib/                  # Utility libraries
│   └── types/                # TypeScript type definitions
├── public/                   # Static assets
├── vercel.json              # Vercel deployment config
└── env.example              # Environment variables template
```

## 🚀 Deployment

### Deploy to Vercel

This project is optimized for Vercel deployment:

1. **Connect Repository**: Import the project in Vercel dashboard
2. **Configure Environment Variables**: Set all required variables in Vercel project settings
3. **Deploy**: Vercel will automatically build and deploy

The project includes a `vercel.json` configuration file that handles:
- Build optimization
- API route timeouts
- Environment configuration

### Environment Variables for Production

Set these in your Vercel project settings:

- `VERCEL_API_TOKEN`
- `VERCEL_TEAM_ID`
- `GOOGLE_APPLICATION_CREDENTIALS_JSON`
- `CRON_SECRET`
- `ALERT_EMAIL`
- `SLACK_WEBHOOK_URL`

## 📊 API Routes

- `/api/vercel-metrics` - Fetch Vercel deployment metrics
- `/api/alerts` - Manage and retrieve alerts
- `/api/soc2-evidence` - Generate SOC2 compliance evidence

## 🔒 SOC2 Compliance

This dashboard is designed with SOC2 compliance in mind:

- ✅ Automated evidence collection
- ✅ Secure credential management
- ✅ Audit trail logging
- ✅ Performance monitoring
- ✅ Change management tracking

## 🔐 Security

- **Never commit `.env.local`** or any files containing credentials
- **Use Vercel Environment Variables** for production secrets
- **Rotate API tokens regularly**
- **Review access logs periodically**
- **All sensitive files are in `.gitignore`**

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support, please open an issue on GitHub or contact the development team.

---

**⚠️ Important Security Note**: This repository uses comprehensive `.gitignore` rules to prevent credential exposure. Always verify that sensitive files are not being tracked before committing changes.
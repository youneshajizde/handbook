# root package.json
{
  "name": "maverick",
  "private": true,
  "version": "0.1.0",
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build"
  },
  "devDependencies": {
    "turbo": "latest"
  },
  "packageManager": "pnpm@9" // version may vary
}


// package.json
{
  "name": "maverick",
  "private": true,
  "version": "0.1.0",
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build"
  },
  "devDependencies": {
    "turbo": "latest"
  },
  "packageManager": "pnpm@9" // version may vary
}


# root turbo.json

{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "dist/**"]
    },
    "dev": {
      "cache": false
    }
  }
}


# How the folder structure should look like 

maverick/
  apps/
    dashboard/     → user dashboard app
    admin/         → admin dashboard app
    landing/       → marketing landing page
  packages/
    ui/            → shared UI components
    utils/         → shared helper functions


# Back in root package.json, tell pnpm where apps & packages live:

// package.json
{
  "name": "maverick",
  "private": true,
  "version": "0.1.0",
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  ...
}

# Create your first Next.js app , inside app/dashboard

pnpm create next-app dashboard --use-pnpm --typescript --eslint

 - do the same with other projects



 


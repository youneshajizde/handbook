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


# Create your first package (UI) Inside packages/ui:

mkdir packages/ui
cd packages/ui
pnpm init -y

{
  "name": "@maverick/ui",
  "version": "0.1.0",
  "main": "index.ts",
  "private": true
}

and make an example component 

// packages/ui/index.tsx
import React from "react";

export const Button = ({ children }: { children: React.ReactNode }) => {
  return (
    <button className="px-4 py-2 rounded bg-blue-600 text-white">
      {children}
    </button>
  );
};


# Use your package in dashboard
In apps/dashboard:


pnpm add @maverick/ui


import { Button } from "@maverick/ui";

export default function Home() {
  return (
    <main>
      <h1>Welcome to Maverick 🚀</h1>
      <Button>Click Me</Button>
    </main>
  );
}





# Run everything from root

pnpm install
pnpm dev




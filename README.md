# Muhammad Ahmad

**Web applications · Machine learning · Developer tools**

I build web applications with React, TypeScript and Python. My work ranges from integrating a hosted model into a nutrition journal to training retail forecasting models and running a voice assistant on a local GPU.

## CalTrack — a nutrition journal with three ways to log a meal

A meal can start with a photo, a USDA food search or a manual entry. For photos, Gemini proposes foods and portions. I built a review step so someone can correct an estimate before it counts toward their daily goals. All three paths feed the same journal. The installable app keeps meal history in the browser and lets people revisit a day or see nutrition trends over the last month.

[Try CalTrack](https://caltrack-wheat.vercel.app) · [Trace a meal through the code](https://github.com/FakeNoTn/caltrack#how-a-meal-becomes-a-daily-total)

## FreshMart — grocery storefront and retail operations dashboard

Customers browse products and promotions. Store owners can upload sales data, explore demand, view forecasts and review recommendations. I built the React dashboard and Python API and trained separate NumPy models for demand classification and sales regression. The training file contained **1,017,209 retail records**. The feature pipeline shifts sales before calculating rolling averages so a sale cannot contribute to its own historical features.

[Open FreshMart](https://freshmart-eight-sand.vercel.app) · [Explore the dashboard](https://github.com/FakeNoTn/freshmart/tree/main/src/pages/dashboard) · [Read the training pipeline](https://github.com/FakeNoTn/retail-forecast-api/blob/main/train.py)

## OptiBiz — business intelligence for small retailers

I built the OptiBiz product site around four interactive dashboard previews covering sales forecasts, demand predictions, business insights and recommendations. The site shows how a retailer would explore the product. The separate FastAPI repository shows how I prepared retail data, implemented the models and served predictions from saved weights.

[Explore OptiBiz](https://optibiz-website.vercel.app) · [Inspect the analytics API](https://github.com/FakeNoTn/retail-forecast-api)

## Local model console — a 4B voice assistant in the terminal

I connected a quantized Qwen3 model to a Textual interface. A user can type or speak, read a streamed answer, hear it through Piper and export the conversation to Word. Faster-Whisper transcribes speech locally. The repository includes the application and setup instructions for running it with your own model files.

[Read the implementation and setup](https://github.com/FakeNoTn/local-model-console)

## Selected web tools

| Project | What you can explore |
| --- | --- |
| [Apex Printer](https://apex-commercial-printing.vercel.app/) | A commercial printing storefront with an operations portal for print-volume forecasts and materials planning. |
| [Resume Builder](https://resume-showcase-coral.vercel.app) | Paste a résumé, edit it in one of nine A4 layouts, tailor it to a job with Gemini and export it as a PDF. |
| [MathDerive](https://github.com/FakeNoTn/math-derive) | Follow a derivation one step at a time and inspect the rule behind each transformation. |
| [Optimizer Visualizer](https://github.com/FakeNoTn/optimizer-visualizer) | Compare how Momentum and Adam move across the same loss surface. |

Based in Lahore, Pakistan. Available for remote projects in web application development, AI integration and analytics dashboards.


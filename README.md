# Md Sadman Sami Khan | Personal Portfolio

I’m a Computer Science and Engineering graduate from the University of Chittagong. My interests include data science, machine learning and, knowledge graphs. This portfolio brings together my undergraduate research, software projects, work experience, and CV.

[Visit my portfolio](https://sadman-sami-khan.vercel.app/) · [Read my CV](public/Sadman_Sami_Khan_CV.pdf)

## Featured projects

| Project | What I built or studied |
| --- | --- |
| [AdaPruner-KGQA](https://github.com/sadmantihan/AdaPruner-KGQA) | My undergraduate thesis uses uncertainty-aware pruning to reduce the number of graph edges examined during multi-hop question answering. I evaluated it within the RoG reasoning pipeline using Python and PyTorch. [Read the thesis](public/thesis/AdaPrunerKGQA-thesis.pdf). |
| [BuildMaster](https://github.com/sadmantihan/buildmaster) | A PHP and MySQL workforce management system with authenticated dashboards for administrators, HR, employees, teams, volunteers, and shareholders. |

AdaPruner-KGQA examined 2.24% fewer edges on WebQSP and 5.05% fewer on CWQ. It retained 99.20% and 98.72% of the answers reachable by RoG on those datasets, respectively.

## Education and experience

**B.Sc. in Computer Science and Engineering, University of Chittagong (2026)**<br>
CGPA **3.66 / 4.00** · Ranked **9th out of 79 students**<br>
Thesis supervised by [Prof. Dr. Rudra Pratap Deb Nath](https://scholar.google.com/citations?user=TkQGAWoAAAAJ&hl=en).

The experience section covers my machine learning internship at FlyRank AI, data annotation work on the World Bank-funded BDAI-HEAT project, and service with the Chittagong University Scientific Society. I also completed all modules of the 2026 Aspire Leaders Program (Cohort 4) and received a [certificate of completion](public/certificates/aspire-leaders-program.pdf).

## Exploring the site

Visitors can open project previews, download the thesis, read the CV in the browser, and send a message through the Formspree contact form. The homepage also includes dated news, a technology toolkit, coursework, and training certificates. The articles section displays an empty state until an article is listed for publication.

## Local development

Use **Node.js 24.x** and **pnpm 10.34.7**, as specified in `package.json`. From the repository root, run:

~~~sh
pnpm install --frozen-lockfile
pnpm dev
~~~

Open [localhost:3000](http://localhost:3000).

| Command | Purpose |
| --- | --- |
| `pnpm typecheck` | Check TypeScript types |
| `pnpm build` | Create a production build |
| `pnpm start` | Serve the production build locally after building |

The site uses Next.js App Router, React, and TypeScript. Tailwind CSS and CSS Modules handle styling, Motion powers animations, and React-PDF renders the CV. Keep the `pdfjs-dist` hoist setting in `.npmrc` so the CV viewer can resolve the PDF.js worker with pnpm.

## Updating the portfolio

| To change | Edit |
| --- | --- |
| Bio, education, coursework, thesis supervisor, or featured projects | [app/home.tsx](app/home.tsx) |
| Work and leadership roles | [components/experience.tsx](components/experience.tsx) |
| Training and activity certificates | [components/certifications.tsx](components/certifications.tsx) and [components/voluntary-certificates.tsx](components/voluntary-certificates.tsx). Store PDFs in [public/certificates](public/certificates). |
| News | Add a dated entry to [app/news/news-list.ts](app/news/news-list.ts). |
| Articles | Create a page under [app/articles](app/articles) and add its slug and summary to [article-list.ts](app/articles/article-list.ts). |
| Technology groups and icons | [components/toolkit.tsx](components/toolkit.tsx) |
| CV and thesis downloads | Replace the linked PDFs in [public](public) and [public/thesis](public/thesis), or update their references if the filenames change. |
| Contact form destination | Update `FORM_ENDPOINT` in [components/contact-form.tsx](components/contact-form.tsx). |
| Site URL, metadata, and indexing | [lib/site.ts](lib/site.ts), [app/layout.tsx](app/layout.tsx), [app/sitemap.ts](app/sitemap.ts), and [app/robots.ts](app/robots.ts) |
| Theme and responsive layout | [app/globals.css](app/globals.css) and the component-specific stylesheets in [components](components) |

## Deployment

For Git-based deployment, push the update to the production branch linked to the Vercel project. For a manual production deployment from PowerShell, the following command uses the CLI version with the JavaScript fallback for Windows:

~~~powershell
pnpm dlx vercel@65.16.0 --prod --scope sadmantihan
~~~

If prompted to link the directory, select the existing `sadman-sami-khan` project.

## Contact

[Email](mailto:samisadman6@gmail.com) · [GitHub](https://github.com/sadmantihan) · [LinkedIn](https://www.linkedin.com/in/md-sadman-sami-khan)
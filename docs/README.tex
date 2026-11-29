\documentclass[10pt,a4paper]{article}

% ---------- packages ----------
\usepackage[margin=1.8cm]{geometry}
\usepackage[T1]{fontenc}
\usepackage{lmodern}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{array}
\usepackage{multicol}
\usepackage{xcolor}
\usepackage{enumitem}
\usepackage{titlesec}
\usepackage{fancyhdr}
\usepackage[hidelinks]{hyperref}

% ---------- style ----------
\definecolor{brand}{HTML}{1F4E79}
\definecolor{accent}{HTML}{2E75B6}
\renewcommand{\familydefault}{\sfdefault}
\setlength{\parindent}{0pt}
\setlength{\parskip}{3pt}
\setlength{\columnsep}{0.7cm}
\renewcommand{\arraystretch}{1.18}
\setlist{nosep, leftmargin=*}

\titleformat{\section}{\large\bfseries\color{brand}}{\thesection}{0.6em}{}[{\color{accent}\titlerule[0.8pt]}]
\titlespacing*{\section}{0pt}{10pt}{5pt}

\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\small\color{brand} Brahmaputra BCN \textbar{} Earth's Future 2026}
\fancyhead[R]{\small\color{brand} \href{https://doi.org/10.1029/2026EF008056}{doi:10.1029/2026EF008056}}
\fancyfoot[C]{\small\thepage}
\renewcommand{\headrulewidth}{0.4pt}

\newcommand{\code}[1]{\texttt{\small #1}}
\newcommand{\fig}[2]{\IfFileExists{#1}{\includegraphics[width=#2]{#1}}{\fbox{\parbox[c][2cm][c]{#2}{\centering\small missing: \texttt{\detokenize{#1}}}}}}
\newcolumntype{L}{>{\raggedright\arraybackslash}X}

\begin{document}

% ---------- title block ----------
\begin{center}
{\color{brand}\rule{\linewidth}{1.2pt}}\\[6pt]
{\Large\bfseries\color{brand} Understanding Interannual Variability of Brahmaputra River Basin Flows Through Bayesian Causal Networks}\\[3pt]{\large Bayesian Causal Networks: Code and Data}\\[6pt]
{\small Naman Kishan Rastogi \quad J.\,S.\ Nanditha \quad Balaji Rajagopalan}\\[2pt]
{\small University of Colorado Boulder \quad\textbar\quad \href{https://github.com/NamanIISc1998/Earth_future_Causality_Data_Rscripts}{github.com/NamanIISc1998/Earth_future_Causality_Data_Rscripts}}\\[4pt]
{\color{brand}\rule{\linewidth}{1.2pt}}
\end{center}

% ---------- 1 overview ----------
\section{Overview}
\begin{multicols}{2}
\textbf{Goal.} Identify which climate drivers cause dry, normal and wet monsoon flow at Bahadurabad (Bangladesh).

\textbf{Approach.} Gaussian Bayesian networks; causal strength as a log$_{10}$ Bayes factor from do-calculus intervention.

\textbf{Drivers.} Niño 1+2, Niño 3, Niño 4, DMI, MJO, eastern and western basin rainfall, gridded tropical SST.

\columnbreak

\begin{tabularx}{\linewidth}{@{}lL@{}}
\toprule
Gauge & Bahadurabad, Brahmaputra \\
Period & 1987 to 2019 (33 years) \\
Seasons & Early (MJ), Peak (JA), Late (SO), Monsoon (JJAS) \\
Conditions & Dry, Normal, Wet ($\pm$0.49 on normal scale) \\
SST grid & 4,487 cells, 2$^\circ$ \\
Rainfall & IMD 0.25$^\circ$, 346 cells \\
\bottomrule
\end{tabularx}
\end{multicols}

\begin{center}
\fig{../figures/Teleconnection_Regions_World2Map_withIndia.png}{0.62\linewidth}\\[-2pt]
{\small Teleconnection regions used as drivers.}
\end{center}

% ---------- 2 quick start ----------
\section{Quick Start}
\begin{multicols}{2}
\textbf{1. Clone}
\begin{verbatim}
git clone https://github.com/NamanIISc1998/\
  Earth_future_Causality_Data_Rscripts.git
\end{verbatim}
\textbf{2. Install R packages}
\begin{verbatim}
install.packages(c("tidyverse","lubridate",
 "bnlearn","gridExtra","cowplot","patchwork",
 "maps","mapdata","sf","metR","ggquiver"))
\end{verbatim}
\textbf{3. Set path} in each \code{.Rmd}:\\
\code{base\_dir <- "/path/to/repo"}

\columnbreak

\textbf{4. Run in order}\\[2pt]
\begin{tabularx}{\linewidth}{@{}clL@{}}
\toprule
\# & Script & Time \\
\midrule
1 & \code{01\_individual\_causality} & $\sim$6 min \\
2 & \code{03\_gridded\_asst\_bf} & $\sim$2.5 h (7 cores) \\
3 & \code{02\_gridded\_sst\_bf} & $\sim$2.5 h (7 cores) \\
4 & \code{04\_composites\_and\_climatology} & $\sim$2 min \\
\bottomrule
\end{tabularx}

\vspace{4pt}
\textbf{Note.} \code{03} before \code{02}: \code{03} writes the correlation tables mapped in \code{02}.

\textbf{Quick test.} \code{grids\_to\_run <- 1:20}, \code{run\_cv <- FALSE}.
\end{multicols}

% ---------- 3 layout ----------
\section{Repository Layout}
\begin{minipage}[t]{0.48\linewidth}
\small
\begin{verbatim}
code/
  01_individual_causality.Rmd
  02_gridded_sst_bf.Rmd
  03_gridded_asst_bf.Rmd
  04_composites_and_climatology.Rmd
data/
  climate_indices/   precipitation/
  streamflow/        sst_gridded/
  composites/        shapefiles/
\end{verbatim}
\end{minipage}\hfill
\begin{minipage}[t]{0.48\linewidth}
\small
\begin{verbatim}
outputs/
  individual_causality/{season}/
  gridded_sst_bayes_factors/{season}/
  gridded_asst_bayes_factors/{season}/
  sst_q_correlation/
  composites/
  precip_climatology/
figures/   Figures 1 to 9 (paper)
docs/      paper, supplement, this PDF
\end{verbatim}
\end{minipage}

% ---------- 4 scripts ----------
\section{Scripts}
{\small
\begin{tabularx}{\linewidth}{@{}l>{\raggedright\arraybackslash}p{5.4cm}L@{}}
\toprule
Script & Network & Main outputs \\
\midrule
\code{01} & \code{[WP][EP][N12][N3][N4][MJO][DMI]}\newline\code{[Q|all seven]} & \code{\{cond\}\_Model1\_Merged\_Bayes\_Factor.csv}, box plots, bar charts \\
\code{02} & \code{[P][SST][Q|P:SST]} per grid & \code{\{Cond\}\_Bayes\_Factor\_Grids.csv}, 4$\times$3 map, SST and Q correlation map \\
\code{03} & \code{[P][SST][ASST][Q|P:SST:ASST]}\newline per grid & Bayes factor grids, \code{Correlation\_\{season\}.csv}, teleconnection map, 4$\times$2 map \\
\code{04} & none (composites, climatology) & SST/SLP/wind and IVT/SLP/wind maps, monthly and seasonal rainfall climatology \\
\bottomrule
\end{tabularx}}

\vspace{3pt}
{\small\textbf{Options} (\code{02}, \code{03}): \code{grids\_to\_run} (default 1:4487) \quad \code{n\_cores} (all minus 1) \quad \code{run\_cv} (leave-one-out CV, default TRUE)}

% ---------- 5 data ----------
\section{Data}
{\small
\begin{tabularx}{\linewidth}{@{}l>{\raggedright\arraybackslash}p{6.2cm}L@{}}
\toprule
Folder & Files & Content \\
\midrule
\code{climate\_\allowbreak{}indices} & \code{N12, N3, N4, DMI, MJO .csv} & Seasonal means per year (\code{Year, Early, Peak, Late, Monsoon}) \\
\code{precipitation} & \code{combined\_\allowbreak{}IMD\_\allowbreak{}rain025\_\allowbreak{}1987\_\allowbreak{}2019.csv} & Daily IMD rainfall, 346 cells (\code{lon\_\allowbreak{}lat}), mm \\
 & \code{precipitation\_\allowbreak{}\{eastern,western\}\_\allowbreak{}92.csv} & Daily rainfall east / west of 92$^\circ$E, plus basin \code{Sum} \\
 & \code{*\_\allowbreak{}seasonal\_\allowbreak{}totals.csv}\newline\code{Seasonal\_\allowbreak{}Yearly\_\allowbreak{}Precip\_\allowbreak{}Total\_\allowbreak{}Sum\_\allowbreak{}1987\_\allowbreak{}2019.csv} & Seasonal totals (P in models) \\
\code{streamflow} & \code{Bahadurabad\_\allowbreak{}Q.csv} & Daily discharge, Apr to Oct, m$^3$/s \\
 & \code{Bahadurabad\_\allowbreak{}seasonal\_\allowbreak{}average\_\allowbreak{}flow.csv} & Seasonal mean discharge (Q in models) \\
\code{sst\_\allowbreak{}gridded} & \code{\{season\}\_\allowbreak{}Gridded\_\allowbreak{}SST.csv}, \code{\_\allowbreak{}ASST.csv} & 33 years $\times$ 4,487 cells, standardised anomalies \\
 & \code{grid\_\allowbreak{}index.csv} & \code{Grid, Lat, Lon, Grid\_\allowbreak{}Number} \\
\code{composites} & \code{IVT, SLP, SST, UWIND, VWIND} & Dry / normal / wet composite anomalies by phase \\
\code{shapefiles} & \code{brahmaputra\_\allowbreak{}basin}, \code{india} & Basin and national boundaries \\
\bottomrule
\end{tabularx}}

\vspace{3pt}
{\small\textbf{ASST.} Peak ASST = Early SST; Late ASST = Peak SST; Early and Monsoon use separate lead periods.}

% ---------- 6 outputs ----------
\section{Outputs}
\begin{multicols}{2}
\textbf{Bayes factor table columns}\\[2pt]
\begin{tabularx}{\linewidth}{@{}lL@{}}
\toprule
\code{num} & Median P(event \textbar{} driver $>$ 0) \\
\code{deno} & Median P(event \textbar{} driver $<$ 0) \\
\code{Bayes.factor} & log$_{10}$(mean num / mean deno) \\
\code{flood\_threshold} & $\pm$0.4912692 (dry / wet) \\
\code{lower, upper} & Normal band limits \\
\code{Grid, Lat, Lon} & Grid cell identifiers \\
\bottomrule
\end{tabularx}

\columnbreak

\textbf{Reading a Bayes factor}\\[2pt]
\begin{tabularx}{\linewidth}{@{}lL@{}}
\toprule
$> 1$ & Strong positive \\
$0.5$ to $1$ & Moderate positive \\
$-0.5$ to $0.5$ & Weak or none \\
$-1$ to $-0.5$ & Moderate negative \\
$< -1$ & Strong negative \\
\bottomrule
\end{tabularx}

\vspace{3pt}
{\small Same cut-offs as the X markers on the maps.}
\end{multicols}

% ---------- 7 method ----------
\section{Method}
\begin{multicols}{2}
\begin{enumerate}
\item Rank transform all variables to standard normal.
\item Flow conditions: Dry $Q \le -0.49$, Wet $Q \ge 0.49$, Normal between.
\item Fit Gaussian Bayesian network (\code{bnlearn::bn.fit}).
\columnbreak
\item Intervene on one driver (\code{mutilated}); truncated normal above $+1$ or below $-1$.
\item Query P(condition) 1000 times per phase (\code{cpquery}).
\item Bayes factor = log$_{10}$ ratio of mean probabilities.
\end{enumerate}
\end{multicols}

% ---------- 8 figures ----------
\clearpage
\section{Key Figures}
\begin{center}
\begin{tabular}{@{}cc@{}}
\fig{../outputs/gridded_sst_bayes_factors/BF_Anomalies_Dry_Normal_Wet_4x3.png}{0.48\linewidth} &
\fig{../outputs/gridded_asst_bayes_factors/BF_Anomalies_Dry_vs_Wet_4x2.png}{0.48\linewidth} \\
\small SST Bayes factors (\code{02}) & \small SST + ASST Bayes factors (\code{03}) \\[6pt]
\fig{../outputs/sst_q_correlation/SST_Q_Correlation_2x2.png}{0.48\linewidth} &
\fig{../outputs/composites/SST_SLP_WIND_Anomalies_DryWet_4x2.png}{0.48\linewidth} \\
\small SST and Q correlation (\code{02}) & \small SST, SLP and wind composites (\code{04}) \\[6pt]
\fig{../outputs/composites/IVT_SLP_Wind_Anomalies_DryWet_4x2.png}{0.48\linewidth} &
\fig{../outputs/precip_climatology/Seasonal_Climatology_Map.png}{0.48\linewidth} \\
\small IVT, SLP and wind composites (\code{04}) & \small Seasonal rainfall climatology (\code{04}) \\
\end{tabular}
\end{center}

% ---------- 9 notes ----------
\section{Notes}
\begin{itemize}
\item Bayes factors come from Monte Carlo sampling; reruns differ from the published values by about 0.002.
\item In \code{03} the intervention is on SST; ASST is an extra parent of Q.
\end{itemize}
% ---------- 10 citation ----------
\section{Citation}
Rastogi, N.\,K., Nanditha, J.\,S., \& Rajagopalan, B. (2026). Understanding interannual variability of Brahmaputra River Basin flows through Bayesian causal networks. \textit{Earth's Future}. \href{https://doi.org/10.1029/2026EF008056}{doi:10.1029/2026EF008056}

\begin{multicols}{2}
\small
\begin{verbatim}
@article{rastogi2026brahmaputra,
  author  = {Rastogi, Naman Kishan and
             Nanditha, J. S. and
             Rajagopalan, Balaji},
  title   = {Understanding Interannual
             Variability of Brahmaputra
             River Basin Flows Through
             Bayesian Causal Networks},
  journal = {Earth's Future},
  year    = {2026},
  doi     = {10.1029/2026EF008056}
}
\end{verbatim}
\columnbreak
\normalsize
\textbf{Contact}\\
Naman Kishan Rastogi\\
University of Colorado Boulder (CEAE / CIRES)\\
\href{mailto:namanrastogiiisc@gmail.com}{namanrastogiiisc@gmail.com}\\[4pt]
\textbf{Issues}\\
\href{https://github.com/NamanIISc1998/Earth_future_Causality_Data_Rscripts/issues}{GitHub issue tracker}
\end{multicols}

\end{document}
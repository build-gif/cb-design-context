{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fnil\fcharset0 Menlo-Regular;}
{\colortbl;\red255\green255\blue255;\red221\green221\blue221;\red19\green19\blue19;\red205\green204\blue213;
\red119\green179\blue197;}
{\*\expandedcolortbl;;\cssrgb\c89412\c89412\c89412;\cssrgb\c9412\c9412\c9412;\cssrgb\c83922\c83922\c86667;
\cssrgb\c53333\c75294\c81569;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\deftab720
\pard\pardeftab720\partightenfactor0

\f0\fs24 \cf2 \cb3 \expnd0\expndtw0\kerning0
\outl0\strokewidth0 \strokec2 #\cf4 \strokec4  \cf5 \strokec5 Crew of Builders - Component Guidelines\cf2 \cb1 \strokec2 \
\
\cb3 ##\cf4 \strokec4  \cf5 \strokec5 Purpose\cf2 \cb1 \strokec2 \
\cb3 Define reusable behavior patterns so new iterations remain consistent.\cb1 \
\
\cb3 ##\cf4 \strokec4  \cf5 \strokec5 Profile Surfaces\cf2 \cb1 \strokec2 \
\
\cb3 ###\cf4 \strokec4  \cf5 \strokec5 Identity Block\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Contains: photo, name, username, headline, location, stage, status toggle.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Must clearly separate editable vs display state.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Save feedback must be visible.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ###\cf4 \strokec4  \cf5 \strokec5 Discoverability Block\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Contains: sector, help tags, looking-for tags.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Explain matching impact near the fields.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Keep tags easy to add/remove with clear limits.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ###\cf4 \strokec4  \cf5 \strokec5 Project Block\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Contains: project URL, project description, optional remove/clear action.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  If project/company name is inferred from URL, state that explicitly.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  If "not building" mode is selected, stale project data must not remain hidden.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Directory Cards\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Show enough signal for relevance decisions quickly.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Prevent low-quality ghost cards (missing key signals).\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Keep meta fields concise and scannable.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Admin Monitoring Components\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Lead with health metrics and high-priority exceptions.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Any alert card should include a clear next action.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Include member-level drilldown links for interventions.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Confirmation Patterns\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Use confirmation or undo for destructive actions.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  For immediate saves, provide explicit status transitions.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Avoid silent data mutation.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Component-Level Design Checklist\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Is the component intent clear from title + layout?\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Is editability obvious?\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Are edge cases defined?\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Is there a clear action after errors?\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Is mobile behavior defined?\cb1 \
\
}
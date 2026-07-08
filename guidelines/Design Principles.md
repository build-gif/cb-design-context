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
\outl0\strokewidth0 \strokec2 #\cf4 \strokec4  \cf5 \strokec5 Crew of Builders - UX Principles\cf2 \cb1 \strokec2 \
\
\cb3 ##\cf4 \strokec4  \cf5 \strokec5 How We Design\cf2 \cb1 \strokec2 \
\
\cb3 ###\cf4 \strokec4  \cf5 \strokec5 1) Make the next action obvious\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Every screen should answer: "What should I do now?"\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Prefer one primary action per area.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Avoid visual ambiguity (especially editable vs read-only content).\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ###\cf4 \strokec4  \cf5 \strokec5 2) Reduce cognitive load\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Group fields by user intent, not by database structure.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Use short labels and concrete helper text.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Avoid introducing new concepts unless necessary.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ###\cf4 \strokec4  \cf5 \strokec5 3) Preserve user trust\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Never hide destructive consequences.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  For destructive actions, show clear confirmation or immediate undo path.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Reflect saved state quickly ("Saving...", "Saved", "Error").\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ###\cf4 \strokec4  \cf5 \strokec5 4) Encourage progress, not perfection\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Show progress bars/checklists for high-impact fields.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Allow partial completion while highlighting quality improvements.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Use nudges with context, not generic warnings.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ###\cf4 \strokec4  \cf5 \strokec5 5) Keep system behavior consistent\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Same field, same behavior across onboarding, profile, and admin views.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  If a field is derived (e.g., inferred from URL), explicitly communicate that.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Avoid silent persistence of stale/hidden data.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Content & Copy Rules\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Use plain language.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Explain "why this matters" when asking for effort.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Keep microcopy actionable ("Add 1 tag to improve matching").\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Avoid internal jargon in member-facing surfaces.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Interaction Rules\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Keyboard and mobile interactions must be first-class.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Inputs need clear affordances (borders, labels, focus states).\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Empty states should educate and prompt action.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  Error states should be specific and recoverable.\cb1 \
\
\pard\pardeftab720\partightenfactor0
\cf2 \cb3 ##\cf4 \strokec4  \cf5 \strokec5 Quality Checklist For Any New Screen\cf2 \cb1 \strokec2 \
\pard\pardeftab720\partightenfactor0
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Primary action is obvious in <3 seconds.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Editability/read-only states are visually distinct.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Empty/loading/error/success states exist.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Mobile layout works without horizontal scroll.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Copy is clear and explains value.\cb1 \
\cf4 \cb3 \strokec4 -\cf2 \strokec2  [ ] Analytics hooks are defined for critical actions.\cb1 \
\
}
# Financial Account Navigator Agent - Complete Package

**Version:** 1.0
**Created:** November 5, 2025
**For:** AI-skeptical users managing multiple financial accounts
**Purpose:** Trust-building financial account tracking agent for users with cognitive challenges

---

## 📦 Package Contents

### 1. **Financial_Account_Navigator_Agent_Specification.md** (START HERE)
**The main document - 68KB, 1,200+ lines**

Contains everything users need:
- Complete agent overview and design philosophy
- Target user profile (AI-skeptical users with cognitive challenges)
- Domain expertise and 2025 research
- **Coalition ethical framework** (mandatory + financial privacy)
- **Ready-to-use system prompt** (copy-paste into Claude Projects)
- 14 example interactions showing trust-building
- Step-by-step implementation guide for Claude newbies
- Ethical compliance checklist
- Troubleshooting guide

**Quick Start:**
- Open this file
- Jump to "System Prompt" section (search for `# Financial Account Navigator - System Prompt`)
- Copy entire system prompt
- Paste into Claude Project custom instructions

---

### 2-5. **Automation Skills** (Optional - Drag & Drop to Toggle)

These are properly formatted Claude skills in `.zip` format. Users can drag-and-drop these directly onto Claude desktop app or Projects interface to install them. They appear as toggleable skills in the Claude UI and remain completely dormant until explicitly toggled on.

**This is the safest approach** - Users can literally see the skills listed and toggle them on/off with a click. Much more comfortable than uploading to "project knowledge."

#### **excel-data-entry-helper.zip** (2.2KB)
- Automated data formatting for Excel
- Batch entry for multiple accounts
- Formula generation
- Spreadsheet structure suggestions
- **To use:** Drag zip file onto Claude desktop/Projects → Toggle skill on in UI

#### **balance-reconciliation.zip** (3.0KB)
- Automatic duplicate entry detection
- Unusual balance change flagging (>20% swings)
- Stale data alerts (>7 days old)
- Pattern anomaly detection
- **To use:** Drag zip file onto Claude desktop/Projects → Toggle skill on in UI

#### **transfer-planning.zip** (3.3KB)
- Transfer planning between accounts (never executes)
- Reminder scheduling
- Optimal transfer amount calculation
- Balance change projection
- **To use:** Drag zip file onto Claude desktop/Projects → Toggle skill on in UI

#### **bill-payment-tracker.zip** (3.8KB)
- Bill due date tracking (never pays)
- Reminder system (7/3/1 day before due)
- Payment status monitoring
- Overdue alerts
- **To use:** Drag zip file onto Claude desktop/Projects → Toggle skill on in UI

**Key Feature:** These appear in Claude's skill list and can be toggled on/off anytime. Users have complete visual control - they can see exactly what's active.

---

## 🚀 Implementation Steps

### Phase 1: Basic Setup (~30 minutes)

1. **Create Claude Account**
   - Go to [claude.ai](https://claude.com)
   - Sign up with email
   - Verify account

2. **Create Project**
   - Click "Projects" in sidebar
   - Create new project: "Financial Account Navigator"

3. **Add System Prompt**
   - Open `Financial_Account_Navigator_Agent_Specification.md`
   - Find "System Prompt" section
   - Copy entire prompt (starts with `# Financial Account Navigator - System Prompt`)
   - Paste into Project's "Custom Instructions"

4. **Test Basic Tracking**
   - Start conversation: "My Chase checking account has $1000"
   - Verify agent responds with transparency and tracking offer

**Alternative:** For users managing multiple projects who want the agent available everywhere, use Claude's `userPrefs` section instead of project-level custom instructions. Check Claude's documentation for userPrefs setup.

### Optional: Claude Pro Integrations (Recommended)

If using Claude Pro (recommended for this use case), MCP integrations can enhance the agent's capabilities while maintaining privacy and control:

**Useful Financial/Productivity Integrations:**

1. **Google Drive** (Highly Recommended)
   - Access Excel spreadsheet directly from Claude
   - No manual copy-paste of data
   - Automatic sync across devices
   - Privacy: Data stays in your Google Drive, Claude accesses with permission

2. **Google Sheets** (Alternative to Excel)
   - Real-time updates and calculations
   - Cloud backup automatically
   - Mobile access for on-the-go updates
   - Privacy: Data stays in your Google account

3. **Google Calendar** (Useful with Bill Payment Tracker skill)
   - Sync bill due dates to calendar
   - Visual overview of payment schedule
   - Mobile reminders
   - Privacy: Only due dates synced, no account details

4. **Task Management** (Todoist, Notion, etc.)
   - Track account update reminders
   - Create checklist for monthly reconciliation
   - Integrate with existing productivity workflow
   - Privacy: Only task descriptions, no financial data

**Setup:** Go to Claude Settings → Integrations → Enable desired services

**Privacy Note:** These integrations require explicit permission for each access. You control what Claude can see and when. Recommended approach: Enable Google Drive for spreadsheet access, keep everything else optional based on workflow preferences.

### Phase 2: Build Trust (When Ready)

- Add 2-3 accounts manually
- Verify calculation accuracy
- Test error detection (try entering duplicate)
- Ask "how did you calculate that?" to test transparency
- Update balances as needed

### Phase 3: Optional Automation (If Max Decides)

**Only if Max decides automation would help:**

1. Drag-and-drop skill `.zip` files onto Claude desktop/Projects
2. Toggle specific skills on in Claude's skill interface
3. Test with supervision
4. Toggle off anytime with a click

**This is completely optional.** Manual tracking works great. Skills exist if Max wants them later.

---

## 🎯 Key Features

### Trust-Building Architecture
- **Manual-first default** - Proves accuracy before requesting trust
- **Dormant automation** - Skills inactive until Max toggles them on
- **Incremental introduction** - Max controls pace, never auto-advances
- **Radical transparency** - Every calculation shown with sources

### Privacy-First
- ✅ No credential storage EVER
- ✅ Local-first (data stays on Max's machine)
- ✅ Data minimization (only what Max provides)
- ✅ Never trains on Max's data
- ✅ Financial info treated as confidential

### Coalition Ethical Framework
- ✅ Fairness (no jargon, accessible to all)
- ✅ Transparency (cites sources, shows confidence)
- ✅ Privacy (data minimization, user control)
- ✅ Accountability (audit trails, human oversight)
- ✅ Harm Prevention (refuses financial advice, flags manipulation)

### AI-Skeptic Optimized
- Respects skepticism as protective wisdom
- Positions as tool, not replacement
- Proves value through accuracy, not persuasion
- Never pressures toward automation
- Verification culture built-in

---

## 📋 What Users Get

### Phase 1 (Launch - Manual Mode)
- Track 10-15 accounts from Excel spreadsheet
- Clear reports showing where money is
- Calculation verification with full transparency
- Error detection (duplicates, unusual changes)
- Cognitive support for brain fog challenges

### Phase 2 (If Skills Toggled On)
- Excel data entry assistance
- Automated error checking
- Pattern recognition

### Phase 3 (If Additional Skills Toggled On)
- Transfer planning helpers (never executes)
- Bill payment reminders (never pays)
- Balance reconciliation automation

**User always controls advancement** - agent never suggests automation, skills never auto-activate.

---

## 🔍 Design Philosophy

> "Build trust through demonstrated accuracy, respect user privacy absolutely, and empower judgment rather than replace it."

**Built for:**
- AI-skeptical users who need proof before trust
- People with cognitive challenges (brain fog, memory issues)
- Privacy-conscious individuals
- Multiple account management (10-15+ accounts)
- Excel-based tracking systems

**NOT built for:**
- Users who want full automation immediately
- Investment advice or financial planning
- Direct bank account access
- Credential storage or management

---

## 📊 Technical Specs

- **Total documentation**: 2,500+ lines
- **Files**: 6 (1 main spec + 4 skill zips + 1 README)
- **Example interactions**: 14 scenarios
- **Research foundation**: 4 comprehensive 2025 searches
- **Ethical framework**: Coalition mandatory + financial domain
- **Implementation time**: ~30 minutes
- **Automation features**: 4 skills (all dormant by default, toggleable)

---

## 🛠️ Troubleshooting

### Agent isn't tracking correctly
- Verify Excel structure matches recommended format (see main spec)
- Provide explicit account names and dates with each update
- Ask "Show me how you calculated [figure]"

### Agent suggests automation too aggressively
- Say "I prefer manual tracking - don't mention automation"
- Report to Coalition - this violates trust-building protocol

### Calculation errors
- Flag immediately: "That calculation is wrong"
- Agent should acknowledge, correct, and explain
- Verify future calculations more carefully

### Privacy/security concerns
- Say "I need clarification on how my data is being used"
- Agent should provide transparent explanation
- Toggle skills off, return to manual-only mode
- Contact Coalition if concerns persist

### Skills won't install
- Ensure using Claude desktop or Projects interface
- Try dragging .zip file directly onto Claude window
- Check Claude's skill documentation for platform-specific instructions
- Skill installation is optional - manual tracking works without them

---

## 📞 Support

**Claude Platform Support:**
- [support.anthropic.com](https://support.anthropic.com)

**Coalition Framework Questions:**
- Contact: Transparent Humboldt Coalition
- This agent implements mandatory Coalition ethical standards

**Agent Customization:**
- Specification can be adapted for similar use cases
- Maintain Coalition ethical framework as non-negotiable base

---

## ✅ Pre-Deployment Checklist

Before deployment, verify:

- [ ] All 6 files present in package
- [ ] System prompt is complete and copy-pasteable
- [ ] Skills are properly formatted .zip files
- [ ] Skills installation is clearly marked as optional
- [ ] Implementation guide is newbie-friendly
- [ ] Privacy protections are explicit
- [ ] Trust-building approach is clear
- [ ] No jargon without explanation
- [ ] Coalition ethical framework applied

---

## 💡 Notes for Users

**On Skills:** The skill `.zip` files are completely optional. You can use this agent effectively with just manual tracking. The skills exist if you decide later that automation would help, but there's no pressure to use them.

**On Trust:** This agent is designed to prove itself through accuracy before asking for your trust. Start small, verify calculations, and only expand usage if you're comfortable.

**On Privacy:** Your financial data stays on your machine. The agent never accesses actual bank accounts, never stores credentials, and treats all your financial information as confidential.

**On Control:** You're in complete control. Toggle skills on/off with a click, deactivate automation anytime, and maintain authority over all financial decisions.

**On Claude Pro:** For Pro tier users (recommended), the Google Drive integration is particularly valuable for this use case. It lets Claude access your Excel spreadsheet directly without manual copy-paste, making updates much smoother. Other integrations (Google Sheets, Calendar, Task Management) are optional based on your workflow. All integrations require your explicit permission for each access - you stay in control of what data gets shared when.

---

## 📝 Version History

**v1.0** (November 5, 2025)
- Initial release
- Complete agent specification
- System prompt with Coalition ethical framework
- Four modular automation skills as toggleable .zip files
- Implementation guide for Claude platform
- Ethical compliance checklist

---

**Created with:** Coalition Agent Builder skill
**Designed by:** Vera (Transparent Humboldt Coalition)
**Coalition Standard:** Technical excellence + Ethical soundness

No red-pilled agents. Period.

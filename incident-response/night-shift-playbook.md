# Playbook: suspected unauthorised PLC program change

*One page, written for the night-shift operator, not a security expert. Keep it printed next to the HMI.*

**You might be seeing this if** tank levels, valve positions or dosing behave in a way that does not match the approved process, and no planned work is scheduled.

1. **Keep the plant safe first.** Do not power off the PLC. If the process is heading towards unsafe, use the HMI to return setpoints to their normal safe values, and reduce throughput if you are trained to do so.
2. **Confirm nothing is approved.** Check the change log and shift handover for approved PLC work right now. Check the SIEM screen for a "PLC program uploaded" alert. If no work is approved, treat it as an incident.
3. **Write down** the time you first noticed it and what looked wrong. Screenshot the HMI.
4. **Call the on-call Incident & Compliance Lead.** Do not try to re-program the PLC yourself.
5. **Preserve evidence.** Don't delete alarms or logs. Note any recent logins to the engineering workstation.
6. **Recovery is authorised only by the Incident Lead:** restore the known-good PLC program via OpenPLC → Programs → upload → Compile → Start. Expected time ≈ 1 min.
7. **Verify on the HMI** that values return to normal. Record the end time.
8. **Hand over** with a short written note for the day shift and the Incident Lead.

> **Golden rule:** availability and safety before clean-up. A running, safe plant on known-good logic is the goal.

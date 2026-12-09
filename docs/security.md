# Security and asset handling

Follow [Uros secrets policy](https://github.com/cwinbama/uros/blob/7056216880fdbedf050667e6f1ca642662f46cf0/docs/security/secrets.md). No project runtime secrets are required or provisioned. Git uses the existing SSH authentication setup; no keys are copied or changed. Craig manages provider access and recovery outside this repository; credential recovery has not been tested here.

Keep credentials, local configuration, private customer drawings and sensitive logs out of Git. Review references for confidentiality and redistribution rights before adding them. Record each asset's provenance, actual license and obligations; no open-source license is assigned to this project by this bootstrap. Generated output is ignored and requires a separate retention plan if needed for recovery. Git alone does not back up ignored output.

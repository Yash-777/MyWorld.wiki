package com.royalenfield.finance.util;

import java.util.Set;

/**

- PanValidatorUtil
- 
- Offline utility for validating Indian PAN (Permanent Account Number) structure
- before making any downstream API calls (e.g., IDFC CREATELOAN).
- 
- PAN Format: AAAAA9999A
- [0-2] → 3 alphabetic chars  : Sequential series (AAA–ZZZ)
- [3]   → 1 alphabetic char   : Entity/Holder type (P, F, C, H, A, T, B, G, J, L)
- [4]   → 1 alphabetic char   : First letter of surname (Person) or entity name
- [5-8] → 4 numeric digits    : Sequential number (0001–9999)
- [9]   → 1 alphabetic char   : Alphabetic check digit
- 
- Reference:
- https://www.razehq.com/blog/Key-Patterns-in-PAN-Aadhaar-CIN-and-GSTIN-for-robust-Due-Diligence
  */
  public final class PanValidatorUtil {

```
// -------------------------------------------------------------------------
// Regex
// -------------------------------------------------------------------------

/** Base structural regex — 5 letters, 4 digits, 1 letter. */
private static final String PAN_CARD_REGEX = "^[A-Z]{5}[0-9]{4}[A-Z]{1}$";

// -------------------------------------------------------------------------
// Enums
// -------------------------------------------------------------------------

/**
 * Error codes aligned with the existing finance error catalogue.
 */
public enum PanError {

    /** PAN is null or blank. */
    INVALID_PAN_BLANK("1025", "PAN Card Number Is Required."),

    /** PAN does not match the base 10-char alphanumeric pattern. */
    INVALID_PAN_CARD_PATTERN("1029", "PAN Card Number Is Invalid."),

    /**
     * 4th character (index 3) is not a recognised entity/holder type.
     * Valid: A, B, C, F, G, H, J, L, P, T
     */
    INVALID_PAN_ENTITY_TYPE("1030", "PAN Entity/Holder Type Character (4th) Is Invalid."),

    /**
     * 5th character (index 4) does not match the first letter of the
     * provided surname (for Persons) or entity name.
     */
    INVALID_PAN_NAME_INITIAL("1031", "PAN 5th Character Does Not Match Applicant Surname Initial.");

    private final String code;
    private final String message;

    PanError(String code, String message) {
        this.code = code;
        this.message = message;
    }

    public String getCode()    { return code; }
    public String getMessage() { return message; }

    @Override
    public String toString() {
        return "[" + code + "] " + message;
    }
}

/**
 * Holder/Entity type encoded at PAN[3] (4th character).
 *
 * Per Income Tax Dept rules:
 *   P – Person (Individual)
 *   F – Firm
 *   C – Company / Corporation
 *   H – Hindu Undivided Family (HUF)
 *   A – Association of Persons (AOP)
 *   T – Trust / AOP (Trust)
 *   B – Body of Individuals (BOI)
 *   G – Government entity
 *   J – Artificial Juridical Person
 *   L – Local Authority
 */
public enum PanEntityType {
    P("Person / Individual"),
    F("Firm"),
    C("Company / Corporation"),
    H("Hindu Undivided Family (HUF)"),
    A("Association of Persons (AOP)"),
    T("Trust"),
    B("Body of Individuals (BOI)"),
    G("Government Entity"),
    J("Artificial Juridical Person"),
    L("Local Authority");

    private final String description;

    PanEntityType(String description) {
        this.description = description;
    }

    public String getDescription() { return description; }

    /** Returns true when the character maps to an Individual / Person holder. */
    public boolean isPerson() {
        return this == P;
    }

    /** Returns true when the PAN belongs to a non-individual business entity. */
    public boolean isNonPerson() {
        return !isPerson();
    }
}

// -------------------------------------------------------------------------
// Result
// -------------------------------------------------------------------------

/**
 * Immutable result object returned by every public validate* method.
 */
public static final class PanValidationResult {

    private final boolean valid;
    private final PanError error;          // null when valid == true
    private final PanEntityType entityType; // null when PAN is structurally invalid

    private PanValidationResult(boolean valid, PanError error, PanEntityType entityType) {
        this.valid      = valid;
        this.error      = error;
        this.entityType = entityType;
    }

    static PanValidationResult ok(PanEntityType entityType) {
        return new PanValidationResult(true, null, entityType);
    }

    static PanValidationResult fail(PanError error) {
        return new PanValidationResult(false, error, null);
    }

    static PanValidationResult fail(PanError error, PanEntityType entityType) {
        return new PanValidationResult(false, error, entityType);
    }

    public boolean isValid()               { return valid; }
    public PanError getError()             { return error; }
    public PanEntityType getEntityType()   { return entityType; }

    /** Convenience: error code string, or null if valid. */
    public String getErrorCode()    { return error != null ? error.getCode()    : null; }
    public String getErrorMessage() { return error != null ? error.getMessage() : null; }

    @Override
    public String toString() {
        return valid
                ? "PanValidationResult{valid=true, entityType=" + entityType + "}"
                : "PanValidationResult{valid=false, error=" + error + "}";
    }
}

// -------------------------------------------------------------------------
// Valid entity-type characters (for fast lookup)
// -------------------------------------------------------------------------

private static final Set<Character> VALID_ENTITY_CHARS;

static {
    VALID_ENTITY_CHARS = new java.util.HashSet<>();
    for (PanEntityType t : PanEntityType.values()) {
        VALID_ENTITY_CHARS.add(t.name().charAt(0));
    }
}

// -------------------------------------------------------------------------
// Constructor — not instantiable
// -------------------------------------------------------------------------

private PanValidatorUtil() {
    throw new UnsupportedOperationException("Utility class");
}

// =========================================================================
// PUBLIC API
// =========================================================================

/**
 * Validates PAN structure only (pattern + 4th char + 5th char NOT checked
 * against any name). Use when no applicant name is available.
 *
 * Checks:
 *  1. Non-blank
 *  2. Matches ^[A-Z]{5}[0-9]{4}[A-Z]{1}$  (INVALID_PAN_CARD_PATTERN)
 *  3. 4th character is a valid entity type  (INVALID_PAN_ENTITY_TYPE)
 *
 * @param pan Raw PAN string from request payload (may be null).
 * @return {@link PanValidationResult}
 */
public static PanValidationResult validatePattern(String pan) {
    return doValidate(pan, null, null);
}

/**
 * Validates PAN and cross-checks the 5th character against the applicant's
 * last name initial. Intended for Individual (P-type) PANs.
 *
 * Checks (in order):
 *  1. Non-blank
 *  2. Matches base pattern                  (INVALID_PAN_CARD_PATTERN)
 *  3. 4th character is a valid entity type  (INVALID_PAN_ENTITY_TYPE)
 *  4. 5th character == first letter of lastName (INVALID_PAN_NAME_INITIAL)
 *
 * @param pan       PAN from payload.
 * @param firstName Applicant first name (used for context; not validated in PAN).
 * @param lastName  Applicant last/surname — its initial must match PAN[4].
 * @return {@link PanValidationResult}
 */
public static PanValidationResult validateWithName(String pan,
                                                   String firstName,
                                                   String lastName) {
    return doValidate(pan, firstName, lastName);
}

/**
 * Returns the {@link PanEntityType} decoded from a structurally valid PAN,
 * or {@code null} if the PAN is invalid.
 *
 * @param pan PAN string (will be normalised to uppercase).
 */
public static PanEntityType getEntityType(String pan) {
    if (pan == null || pan.isBlank()) return null;
    String normalised = pan.trim().toUpperCase();
    if (!normalised.matches(PAN_CARD_REGEX)) return null;
    char entityChar = normalised.charAt(3);
    try {
        return PanEntityType.valueOf(String.valueOf(entityChar));
    } catch (IllegalArgumentException e) {
        return null;
    }
}

/**
 * Quick boolean check — returns {@code true} only when the PAN passes all
 * structural validations (pattern + 4th char). Does NOT check name initial.
 *
 * @param pan PAN string.
 */
public static boolean isValidPan(String pan) {
    return validatePattern(pan).isValid();
}

// =========================================================================
// PRIVATE HELPERS
// =========================================================================

private static PanValidationResult doValidate(String pan,
                                               String firstName,
                                               String lastName) {
    // ── Step 1: Null / blank guard
    if (pan == null || pan.isBlank()) {
        return PanValidationResult.fail(PanError.INVALID_PAN_BLANK);
    }

    final String normalised = pan.trim().toUpperCase();

    // ── Step 2: Base pattern  ^[A-Z]{5}[0-9]{4}[A-Z]{1}$
    if (!normalised.matches(PAN_CARD_REGEX)) {
        return PanValidationResult.fail(PanError.INVALID_PAN_CARD_PATTERN);
    }

    // ── Step 3: 4th character — entity / holder type
    char entityChar = normalised.charAt(3);
    PanEntityType entityType;
    try {
        entityType = PanEntityType.valueOf(String.valueOf(entityChar));
    } catch (IllegalArgumentException e) {
        // Character not in enum → invalid
        return PanValidationResult.fail(PanError.INVALID_PAN_ENTITY_TYPE);
    }

    // ── Step 4: 5th character — surname / entity-name initial (only when name supplied)
    if (lastName != null && !lastName.isBlank()) {
        char panNameInitial    = normalised.charAt(4);
        char applicantInitial  = Character.toUpperCase(lastName.trim().charAt(0));

        if (panNameInitial != applicantInitial) {
            // Return entity type alongside the error so caller still knows the type
            return PanValidationResult.fail(PanError.INVALID_PAN_NAME_INITIAL, entityType);
        }
    }

    return PanValidationResult.ok(entityType);
}

// =========================================================================
// QUICK DEMO (remove before production)
// =========================================================================

public static void main(String[] args) {
    System.out.println("=== PanValidatorUtil Demo ===\n");

    record TestCase(String label, String pan, String firstName, String lastName) {}

    java.util.List<TestCase> cases = java.util.List.of(
        new TestCase("Valid individual (Jain → J matches PAN[4])",
                     "BREJJ1274F", "Rajat", "Jain"),
        new TestCase("Invalid — PAN[3] 'Q' is not a valid entity char",
                     "BREQW1234F", "Rajat", "Jain"),
        new TestCase("Invalid — PAN[3] 'M' is not a valid entity char",
                     "BREMW1274F", "Rajat", "Jain"),
        new TestCase("Invalid — name initial mismatch (surname=Jain, PAN[4]=W)",
                     "BREPW1234F", "Rajat", "Jain"),
        new TestCase("Valid company PAN (no name check)",
                     "AABCS1234A", null, null),
        new TestCase("Invalid — pattern too short",
                     "ABCD1234F", null, null),
        new TestCase("Blank PAN",
                     "", "Rajat", "Jain")
    );

    for (TestCase tc : cases) {
        PanValidationResult result = tc.lastName() != null
                ? validateWithName(tc.pan(), tc.firstName(), tc.lastName())
                : validatePattern(tc.pan());

        System.out.printf("[%-55s]%n  PAN: %-15s → %s%n%n",
                tc.label(), tc.pan(), result);
    }
}
```

}
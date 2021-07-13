# Dokumentation für SMS und Voice-Agenten in ActiveWorkflow

ActiveWorkflow ist eine Automatisierungsplattform auf der verschiedene Agenten in einem
Workflow kombiniert werden.

In dieser Dokumentation für unsere ActiveWorkflow Agenten finden Sie Informationen zum
SMS-Agenten und zum Voice-Agenten von sms77.io

## ActiveWorkflow SMS-Agent

Zum SMS Agenten auf <a href='https://github.com/sms77io/active-workflow-sms'
target='_blank' rel='noopener'>GitHub</a>.

### Funktion

Mit dem SMS-Agenten können Sie einen automatisierten SMS-Versand in Ihren Workflow
einbinden.

#### Installation

Detaillierten Installationsanweisungen finden Sie
im <a href='https://github.com/sms77io/active-workflow-sms/blob/master/README.md' target='_blank' rel='noopener'>
SMS-Agent-Repository</a>.

##### Einstellungsmöglichkeiten

<dl>
    <dt>apiKey</dt>
    <dd>
        Ihr API-Schlüssel von sms77.io. Die Option kann auch als Umgebungsvariable
        SMS77_API_KEY definiert werden – <b>erforderlich</b>.
    </dd>
    <dt>debug</dt>
    <dd>
        Aktivieren Sie die Debug-Funktion, wenn Sie Ihre SMS nicht tatsächlich versenden,
        sondern nur testen möchten – <b>optional (true/false)</b>.
    </dd>
    <dt>delay</dt>
    <dd>
        Ein Wert formatiert als <i>Unix-Timestamp</i> oder <i>yyyy-mm-dd hh:ii</i>
        versendet die SMS später zum angegebenen Zeitpunkt – <b>optional</b>.
    </dd>
    <dt>flash</dt>
    <dd>
        Aktivieren, um eine Flash-SMS zu versenden – <b>optional (true/false)</b>.
    </dd>
    <dt>foreign_id</dt>
    <dd>
        Frei wählbaren Wert eingeben, der bei Callbacks zurückgegeben werden soll. Max. 64
        Zeichen bestehend aus <code>a-z, A-Z, 0-9, .-_@</code> – <b>optional</b>.
    </dd>
    <dt>from</dt>
    <dd>
        Überschreiben Sie den hinterlegten Standard-Absendernamen. Maximal elf
        alphanumerische oder 16 numerische
        Zeichen – <b>optional</b>.
    </dd>
    <dt>label</dt>
    <dd>
        Alternatives <a href='https://help.sms77.io/en/labels-1'
    >Label</a> für beliebige Nutzung. Max. 100 Zeichen bestehend aus <code>a-z, A-Z, 0-9,
        .-_@</code> – <b>optional</b>.
    </dd>
    <dt>no_reload</dt>
    <dd>
        Wenn <i>true</i>, deaktiviert Reload-Sperre und ermöglicht erneutes Versenden
        identischer Nachrichten innerhalb von 180 Sekunden nach Versand – <b>optional
        (true/false)</b>.
    </dd>
    <dt>performance_tracking</dt>
    <dd>
        Wenn <i>true</i>, aktiviert <a
            href='https://help.sms77.io/de/performance-tracking'>
        Performance Tracking</a> für URL im SMS-Text – <b>optional (true/false)</b>.
    </dd>
    <dt>text</dt>
    <dd>
        Geben Sie hier den gewünschten Inhalt der Nachricht ein – <b>optional</b>.
    </dd>
    <dt>to</dt>
    <dd>Empfängernummer – möglich sind Nummern, aber auch Kontakte und Gruppennamen aus
        dem Kontaktbuch. Mehrere Empfänger durch Kommata trennen – <b>erforderlich</b>.
    </dd>
    <dt>ttl</dt>
    <dd>
        Überschreiben Sie die standardmäßige Gültigkeitsdauer von 2880 Minuten – <b>optional
        (Ganzzahl)</b>.
    </dd>
    <dt><a href='https://en.wikipedia.org/wiki/User_Data_Header'
           target='_blank'
           rel='noopener'>udh</a></dt>
    <dd>
        Versand als 8-Bit Binär-SMS wenn gesetzt und Variable <i>text</i>
        Hexcode enthält – <b>optional</b>.
    </dd>
    <dt>unicode</dt>
    <dd>
        Der Wert <i>true</i> erzwingt eine Unicode-Codierung. Ansonsten werden Unicode-SMS
        automatisch erkannt – <b>optional (true/false)</b>.
    </dd>
    <dt>utf8</dt>
    <dd>
        Der Wert <i>true</i> erzwingt den UTF8-Zeichensatz und überschreibt die
        automatische API-Erkennung – <b>optional (true/false)</b>.
    </dd>
</dl>

##### Support

Brauchen Sie Hilfe bei der Installation oder Nutzung unserer
ActiveWorkflow-Agenten? <a href='mailto:support@sms77.io'>Kontaktieren Sie uns</a>!

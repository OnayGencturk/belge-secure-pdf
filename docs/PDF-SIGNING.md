# PDF signing / PDF imzalama

[English](#en) · [Türkçe](#tr) · [Français](#fr) · [Nederlands (BE)](#nl-be) · [Deutsch](#de)

<a name="en"></a>

## English · PDF signing guide

### Visual signature steps

Draw, type or add a signature image to place a visible mark on the page.

#### 1. Choose a visual method

Open the PDF and go to Protection → Sign. Choose Draw signature, Typed name or Signature image. The example supplies a signer name and a typed signature.

![The PDF Sign panel shows Typed name with sample signing details.](images/signing/en-visual-method.webp)

#### 2. Place the signature and save a copy

Select the signature area and drag a box on the page. Preview its position and select OK. Review the output options, then use Save signed copy to create a new file.

A visual signature does not provide certificate verification.

![Live preview of the sample visual signature placed on the PDF page.](images/signing/en-visual-placement.webp)

### Certificate-based signing steps

Finish editing, sign a separate PDF copy with a certificate and review verification for the open document.

#### 1. Choose a signing certificate

In Protection → Sign, choose Card / certificate. Scan for compatible Windows cards and tokens, or choose a PFX/P12 file. Set the signature area, review the output options and save the signed copy. The card provider may ask for a PIN.

Card and token compatibility depends on the Windows provider.

![The PDF signing panel shows a sample PFX certificate selected.](images/signing/en-certificate-source.webp)

#### 2. Verify the signed copy

Reopen the signed PDF and choose Protection → Sign → Verify signature now. Read the findings for document integrity, certificate trust, revocation and timestamp evidence separately.

The example certificate does not represent a qualified signature. Document integrity and certificate trust are separate findings.

![Verification result for a PDF signed with an example certificate.](images/signing/en-certificate-verify.webp)

### Regional requirements

- EU eIDAS requires a qualified certificate and a qualified signature creation device for a qualified electronic signature. Check the relevant trust service and ask the recipient which profile they accept. [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910)
- When a qualified service is required in the UK, check the service and its status in the ICO’s UK Trusted List. Confirm the required signature with the recipient. [ICO](https://ico.org.uk/for-organisations/guide-to-eidas/uk-trusted-list/)
- Türkiye’s Law No. 5070 requires a qualified electronic certificate and a secure signature creation device for a secure electronic signature. Check the certificate provider and the receiving organisation’s requirements. [BTK](https://www.btk.gov.tr/e-imza-ile-ilgili-sikca-sorulan-sorular)

<a name="tr"></a>

## Türkçe · PDF imzalama kılavuzu

### Görsel imza adımları

Çizim, yazı veya bir imza görseli ekleyin. Bu yöntem sayfaya görünür bir işaret ekler.

#### 1. Görsel imza yöntemini seçin

PDF’yi açın ve Koruma → İmzala’ya gidin. İmza çiz, Ad yazarak veya İmza görseli seçeneklerinden birini seçin. Örnekte imzalayan adı ve yazılı imza giriliyor.

![PDF İmzala panelinde Ad yazarak yöntemi ve örnek imza bilgileri.](images/signing/tr-visual-method.webp)

#### 2. İmzayı yerleştirin ve kopyayı kaydedin

İmza alanını seç’e tıklayıp sayfada bir kutu çizin. Konumu önizleyin ve Tamam’ı seçin. Çıktı ayarlarını gözden geçirip İmzalı kopyayı kaydet ile yeni bir dosya oluşturun.

Görsel imza sertifika doğrulaması sağlamaz.

![Örnek görsel imzanın PDF sayfasındaki yerleşim önizlemesi.](images/signing/tr-visual-placement.webp)

### Sertifikalı imza adımları

Düzenlemeleri tamamlayın. Ardından ayrı bir PDF kopyasını sertifikayla imzalayın ve açık dosyanın doğrulama sonucunu okuyun.

#### 1. İmzalama sertifikasını seçin

Koruma → İmzala’da Kart / sertifika seçin. Windows’ta kullanılabilir kart ve token’ları tarayın ya da PFX/P12 dosyasını seçin. İmza alanını yerleştirin, çıktı ayarlarını kontrol edin ve imzalı kopyayı kaydedin. Gerekirse kart sağlayıcısı PIN ister.

Kart ve token uyumu, Windows sağlayıcısına bağlıdır.

![PDF imzalama panelinde örnek PFX sertifikası seçili.](images/signing/tr-certificate-source.webp)

#### 2. İmzalı kopyayı doğrulayın

İmzalı PDF’yi yeniden açıp Koruma → İmzala → İmzayı şimdi doğrula’yı kullanın. Belge bütünlüğü, sertifika güveni, iptal bilgisi ve zaman damgası bulgularını ayrı ayrı okuyun.

Ekrandaki örnek sertifika nitelikli imza örneği değildir. Belge bütünlüğü ile sertifikaya duyulan güven ayrı sonuçlardır.

![Örnek sertifikayla imzalanan PDF’nin doğrulama sonucu.](images/signing/tr-certificate-verify.webp)

### Bölgesel gereksinimler

- AB’de eIDAS kapsamında nitelikli elektronik imza için nitelikli sertifika ve nitelikli imza oluşturma aracı gerekir. Güven hizmetini ve alıcının kabul ettiği imza profilini kontrol edin. [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910)
- Birleşik Krallık’ta nitelikli hizmet gerektiğinde sağlayıcının ve hizmetin durumunu ICO’nun UK Trusted List kaydından kontrol edin. İmza gereksinimini alıcıyla doğrulayın. [ICO](https://ico.org.uk/for-organisations/guide-to-eidas/uk-trusted-list/)
- Türkiye’de 5070 sayılı Kanun kapsamında güvenli elektronik imza için nitelikli elektronik sertifika ve güvenli imza oluşturma aracı gerekir. Sağlayıcıyı ve alıcı kurumun gereksinimlerini kontrol edin. [BTK](https://www.btk.gov.tr/e-imza-ile-ilgili-sikca-sorulan-sorular)

<a name="fr"></a>

## Français · Guide de signature PDF

### Étapes de la signature visuelle

Dessinez, saisissez ou importez une image de signature pour placer une marque visible sur la page.

#### 1. Choisir une méthode visuelle

Ouvrez le PDF et accédez à Protection → Signer. Choisissez de dessiner la signature, de saisir un nom ou d’utiliser une image. L’exemple renseigne le nom du signataire et une signature saisie.

![Le panneau de signature PDF affiche la saisie du nom et des données d’exemple.](images/signing/fr-visual-method.webp)

#### 2. Placer la signature et enregistrer une copie

Sélectionnez la zone de signature et tracez un cadre sur la page. Vérifiez la position et confirmez. Contrôlez les options de sortie puis enregistrez la copie signée dans un nouveau fichier.

Une signature visuelle ne permet pas la vérification par certificat.

![Aperçu de la signature visuelle d’exemple sur la page du PDF.](images/signing/fr-visual-placement.webp)

### Étapes de la signature par certificat

Terminez les modifications, signez une copie distincte du PDF par certificat puis consultez le résultat de vérification du document ouvert.

#### 1. Choisir le certificat de signature

Dans Protection → Signer, choisissez Carte / certificat. Recherchez les cartes et jetons compatibles avec Windows ou sélectionnez un fichier PFX/P12. Placez la zone de signature, vérifiez les options de sortie et enregistrez la copie signée. Le fournisseur de la carte peut demander le code PIN.

La compatibilité des cartes et jetons dépend du fournisseur Windows.

![Le panneau de signature PDF affiche un certificat PFX d’exemple sélectionné.](images/signing/fr-certificate-source.webp)

#### 2. Vérifier la copie signée

Rouvrez le PDF signé et lancez la vérification dans Protection → Signer. Consultez séparément l’intégrité du document, la confiance du certificat, la révocation et la preuve d’horodatage.

Le certificat d’exemple ne représente pas une signature qualifiée. L’intégrité du document et la confiance du certificat sont deux résultats distincts.

![Résultat de vérification d’un PDF signé avec un certificat d’exemple.](images/signing/fr-certificate-verify.webp)

### Exigences par juridiction

- Dans l’UE, eIDAS exige un certificat qualifié et un dispositif qualifié de création de signature pour une signature électronique qualifiée. Vérifiez le service de confiance et le profil accepté par le destinataire. [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910)
- Au Royaume-Uni, lorsqu’un service qualifié est requis, consultez le statut du service dans la UK Trusted List de l’ICO. Confirmez les exigences auprès du destinataire. [ICO](https://ico.org.uk/for-organisations/guide-to-eidas/uk-trusted-list/)
- En Turquie, la loi nº 5070 exige un certificat électronique qualifié et un dispositif sécurisé de création de signature pour une signature électronique sécurisée. Vérifiez le prestataire et les exigences du destinataire. [BTK](https://www.btk.gov.tr/e-imza-ile-ilgili-sikca-sorulan-sorular)

<a name="nl-be"></a>

## Nederlands (BE) · Handleiding voor PDF-ondertekening

### Stappen voor een visuele handtekening

Teken, typ of voeg een handtekeningafbeelding toe als zichtbaar teken op de pagina.

#### 1. Kies een visuele methode

Open de pdf en ga naar Bescherming → Ondertekenen. Kies een getekende handtekening, een getypte naam of een afbeelding. Het voorbeeld gebruikt een naam van de ondertekenaar en een getypte handtekening.

![Het ondertekenpaneel toont de getypte naam en voorbeeldgegevens.](images/signing/nl-BE-visual-method.webp)

#### 2. Plaats de handtekening en sla een kopie op

Selecteer het handtekeninggebied en sleep een kader op de pagina. Controleer de positie in het voorbeeld en bevestig. Bekijk de uitvoeropties en sla de ondertekende kopie op als een nieuw bestand.

Een visuele handtekening biedt geen certificaatverificatie.

![Voorbeeld van de geplaatste visuele handtekening op de pdf-pagina.](images/signing/nl-BE-visual-placement.webp)

### Stappen voor ondertekenen met een certificaat

Rond de bewerkingen af. Onderteken een aparte pdf-kopie met een certificaat en bekijk de verificatie van het geopende document.

#### 1. Kies het ondertekeningscertificaat

Kies bij Bescherming → Ondertekenen voor Kaart / certificaat. Zoek compatibele Windows-kaarten en tokens of kies een PFX/P12-bestand. Plaats het handtekeninggebied, controleer de uitvoeropties en sla de ondertekende kopie op. De kaartaanbieder kan om een pincode vragen.

Kaart- en tokencompatibiliteit hangt af van de Windows-provider.

![Het pdf-ondertekenpaneel toont een geselecteerd PFX-voorbeeldcertificaat.](images/signing/nl-BE-certificate-source.webp)

#### 2. Verifieer de ondertekende kopie

Open de ondertekende pdf opnieuw en start de verificatie via Bescherming → Ondertekenen. Controleer documentintegriteit, certificaatvertrouwen, intrekkingsgegevens en tijdstempelbewijs afzonderlijk.

Het voorbeeldcertificaat staat niet voor een gekwalificeerde handtekening. Documentintegriteit en certificaatvertrouwen zijn aparte bevindingen.

![Verificatieresultaat van een pdf die met een voorbeeldcertificaat is ondertekend.](images/signing/nl-BE-certificate-verify.webp)

### Vereisten per rechtsgebied

- Voor een gekwalificeerde elektronische handtekening vereist eIDAS in de EU een gekwalificeerd certificaat en een gekwalificeerd middel voor het aanmaken van handtekeningen. Controleer de vertrouwensdienst en vraag welk profiel de ontvanger aanvaardt. [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910)
- Controleer in het Verenigd Koninkrijk zo nodig de status van de gekwalificeerde dienst op de UK Trusted List van de ICO. Stem de vereisten af met de ontvanger. [ICO](https://ico.org.uk/for-organisations/guide-to-eidas/uk-trusted-list/)
- In Turkije vereist wet nr. 5070 voor een veilige elektronische handtekening een gekwalificeerd elektronisch certificaat en een veilig middel voor het aanmaken van handtekeningen. Controleer de aanbieder en de vereisten van de ontvanger. [BTK](https://www.btk.gov.tr/e-imza-ile-ilgili-sikca-sorulan-sorular)

<a name="de"></a>

## Deutsch · Anleitung zum Signieren von PDFs

### Schritte für eine sichtbare Unterschrift

Zeichnen Sie, tippen Sie oder fügen Sie ein Unterschriftsbild ein, um eine sichtbare Markierung auf der Seite zu platzieren.

#### 1. Eine sichtbare Methode wählen

Öffnen Sie die PDF und wählen Sie Schutz → Signieren. Wählen Sie eine Zeichnung, einen eingegebenen Namen oder ein Unterschriftsbild. Das Beispiel verwendet einen Unterzeichnernamen und eine eingegebene Unterschrift.

![Der PDF-Signaturbereich zeigt einen eingegebenen Namen und Beispieldaten.](images/signing/de-visual-method.webp)

#### 2. Unterschrift platzieren und Kopie speichern

Wählen Sie den Unterschriftsbereich und ziehen Sie einen Rahmen auf der Seite. Prüfen Sie die Position in der Vorschau und bestätigen Sie sie. Prüfen Sie die Ausgabeoptionen und speichern Sie die signierte Kopie unter einem neuen Namen.

Eine sichtbare Unterschrift ermöglicht keine Zertifikatsprüfung.

![Vorschau der platzierten sichtbaren Beispielunterschrift auf der PDF-Seite.](images/signing/de-visual-placement.webp)

### Schritte für eine zertifikatbasierte Signatur

Schließen Sie die Bearbeitung ab. Signieren Sie eine separate PDF-Kopie mit einem Zertifikat und prüfen Sie das Ergebnis für das geöffnete Dokument.

#### 1. Signaturzertifikat wählen

Öffnen Sie Schutz → Signieren und wählen Sie Karte / Zertifikat. Suchen Sie nach kompatiblen Windows-Karten oder Token oder wählen Sie eine PFX/P12-Datei. Platzieren Sie den Signaturbereich, prüfen Sie die Ausgabeoptionen und speichern Sie die signierte Kopie. Der Kartenanbieter kann eine PIN abfragen.

Die Kompatibilität von Karten und Token hängt vom Windows-Anbieter ab.

![Im PDF-Signaturbereich ist ein PFX-Beispielzertifikat ausgewählt.](images/signing/de-certificate-source.webp)

#### 2. Signierte Kopie prüfen

Öffnen Sie die signierte PDF erneut und starten Sie die Prüfung unter Schutz → Signieren. Lesen Sie Dokumentintegrität, Zertifikatsvertrauen, Widerrufsinformationen und Zeitstempelnachweise getrennt.

Das Beispielzertifikat steht nicht für eine qualifizierte Signatur. Dokumentintegrität und Zertifikatsvertrauen sind separate Ergebnisse.

![Prüfergebnis für eine mit einem Beispielzertifikat signierte PDF.](images/signing/de-certificate-verify.webp)

### Anforderungen nach Rechtsraum

- In der EU verlangt eIDAS für eine qualifizierte elektronische Signatur ein qualifiziertes Zertifikat und eine qualifizierte Signaturerstellungseinheit. Prüfen Sie den Vertrauensdienst und fragen Sie nach dem akzeptierten Signaturprofil. [eIDAS](https://eur-lex.europa.eu/eli/reg/2014/910)
- Wenn im Vereinigten Königreich ein qualifizierter Dienst erforderlich ist, prüfen Sie dessen Status in der UK Trusted List des ICO. Klären Sie die Anforderungen mit dem Empfänger. [ICO](https://ico.org.uk/for-organisations/guide-to-eidas/uk-trusted-list/)
- In der Türkei verlangt Gesetz Nr. 5070 für eine sichere elektronische Signatur ein qualifiziertes elektronisches Zertifikat und eine sichere Signaturerstellungseinheit. Prüfen Sie den Anbieter und die Anforderungen des Empfängers. [BTK](https://www.btk.gov.tr/e-imza-ile-ilgili-sikca-sorulan-sorular)

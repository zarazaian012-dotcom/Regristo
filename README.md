const NOMBRE_HOJA = "Registros";
const CORREO_DESTINO = "tu-correo-del-proyecto@gmail.com";

function doPost(e) {
  try {
    const hoja = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(NOMBRE_HOJA);
    if (!hoja) {
      throw new Error("No existe la pestaña Registros.");
    }

    const d = e.parameter || {};
    const fecha = new Date();

    hoja.appendRow([
      fecha,
      d.Ambulancia || "",
      d.Responsable || "",
      d.Kilometraje || "",
      d.Estado_General || "",
      d.Combustible || "",
      d.Luces_Sirena || "",
      d.Neumaticos_Carroceria || "",
      d.Desfibrilador || "",
      d.Oxigeno || "",
      d.Material_Medicacion || "",
      d.Limpieza || "",
      d.Observaciones || ""
    ]);

    const asunto = `[Revisión] ${d.Ambulancia || "Unidad"} - ${d.Estado_General || ""}`;
    const cuerpo =
      `Fecha/Hora: ${fecha.toLocaleString("es-ES")}\n` +
      `Ambulancia: ${d.Ambulancia || ""}\n` +
      `Responsable: ${d.Responsable || ""}\n` +
      `Kilometraje: ${d.Kilometraje || ""}\n` +
      `Estado general: ${d.Estado_General || ""}\n` +
      `Combustible: ${d.Combustible || ""}\n` +
      `Luces y sirena: ${d.Luces_Sirena || ""}\n` +
      `Neumáticos y carrocería: ${d.Neumaticos_Carroceria || ""}\n` +
      `Desfibrilador: ${d.Desfibrilador || ""}\n` +
      `Oxígeno: ${d.Oxigeno || ""}\n` +
      `Material y medicación: ${d.Material_Medicacion || ""}\n` +
      `Limpieza: ${d.Limpieza || ""}\n` +
      `Observaciones: ${d.Observaciones || "Ninguna"}`;

    MailApp.sendEmail(CORREO_DESTINO, asunto, cuerpo);

    return ContentService
      .createTextOutput(JSON.stringify({ ok: true }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: err.message }))
      .setMimeType(ContentService.MimeType.JSON);
  }
} https://script.google.com/macros/s/AKfycbxvwovG12xbH3PGmPPtBpqmLjHprTpkXgRDU3Fsipyl88MaPTjZDMUF8yY_IDBx-6u_5A/exec"

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package servlet;

import model.BranchPerformance;
import java.io.FileNotFoundException;
import model.HourlyBranchSummary;
import javax.swing.JTable;
import javax.swing.table.DefaultTableModel;
import net.sf.jasperreports.engine.data.JRTableModelDataSource;
//
import com.sun.net.ssl.internal.ssl.Provider;
import java.io.BufferedReader;
import java.io.ByteArrayOutputStream;
import java.io.FileReader;
import java.io.IOException;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Calendar;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.SortedSet;
import java.util.TreeSet;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.activation.DataSource;
import javax.mail.Message;
import javax.mail.MessagingException;
import javax.mail.Session;
import javax.mail.Transport;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeMessage;
import javax.mail.util.ByteArrayDataSource;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import net.sf.jasperreports.engine.JRException;
import net.sf.jasperreports.engine.JRExporterParameter;
import net.sf.jasperreports.engine.JasperCompileManager;
import net.sf.jasperreports.engine.JasperExportManager;
import net.sf.jasperreports.engine.JasperFillManager;
import net.sf.jasperreports.engine.JasperPrint;
import net.sf.jasperreports.engine.JasperReport;
import net.sf.jasperreports.engine.design.JasperDesign;
import net.sf.jasperreports.engine.export.JRXlsAbstractExporterParameter;
import net.sf.jasperreports.engine.export.ooxml.JRXlsxExporter;
import net.sf.jasperreports.engine.xml.JRXmlLoader;
import org.apache.commons.lang.CharEncoding;
import org.springframework.mail.javamail.MimeMessageHelper;
import static servlet.branchname.getInternetAddresses;

/**
 *
 * @author salinda
 */
public class HourlyBranchSummaryReport {

    private final JTable table = new javax.swing.JTable();

    public byte[] report(int branch_id, String branchName, String startdateTxt, String enddateTxt, Connection con, String fileRoot, HttpServletRequest request, HttpServletResponse response, String sCurrentLine_host, String sCurrentLine_port, String sCurrentLine_email_password, String sCurrentLine_email, String sCurrentLine_txt_email) throws FileNotFoundException, SQLException, JRException, IOException, MessagingException {
        table.setModel(new javax.swing.table.DefaultTableModel(
                new Object[][]{},
                new String[]{
                    "Date",
                    "hour",
                    "totaltickets",
                    "ticketserved",
                    "servedwithintargetwait",
                    "servedaftertargetwait",
                    "noshowwithintargetwait",
                    "noshowaftertargetwait",
                    "maxservicetime",
                    "maxwaittime",
                    "avgservicetime",
                    "avgwaittime",
                    "totalServedtickets",
                    "totalnoshow"

                }
        ));
        HourlyBranchSummaryReport br = new HourlyBranchSummaryReport();

        HashMap<String, HourlyBranchSummary> map = new HashMap<String, HourlyBranchSummary>();
        Connection conection = con;
        Statement statement = conection.createStatement();
        String reciever = request.getParameter("receiver");
        String recievercc = request.getParameter("receivercc");

        String[] rc = reciever.split(",");

        String email_txt_fileRoot = fileRoot;
        String email_txt_jrxmlFile = email_txt_fileRoot + "emailtext.txt";
        FileReader email_txt_fr = new FileReader(email_txt_jrxmlFile);
        BufferedReader email_txt_br = new BufferedReader(email_txt_fr);

        // System.out.println("coNo---" + request.getParameter("coNo"));
        DefaultTableModel dtm = (DefaultTableModel) table.getModel();
        String sql = "select t.date "
                + " ,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours,"
                + "concat(t.date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00'))as dateHour "
                + "from ticket t "
                + " where t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'"
                + " AND t.BranchId='" + branch_id + "'"
                + "group by t.date,Hours order by t.date,Hours";

        ResultSet rst = statement.executeQuery(sql);
        
        System.out.println(sql);

        dtm.setRowCount(0);

        String date = "";
        boolean first = false;
        String jrxmlFile = "";
        String avgServiceTime = "";
        String avgWaitime = ""; 
        if (rst.next()) {
            rst.previous();
            while (rst.next()) {
                map.put(rst.getString(3), new HourlyBranchSummary());
                System.out.println("---tt--" + rst.getString(3));

            }

            String sql2A = " SELECT t.Date as date \n"
                    + "   ,count(t.ticketId) as issuedticket "
                    + " ,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours,"
                    + "concat(t.date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00'))as dateHour "
                    + "\n"
                    + "    from ticket t\n"
                    + "    where\n"
                    //  + "    t.TransferType is null or t.TransferType='transfer_manual' and"
                    + "    t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "' "
                    + "    AND t.FromDoc='0' \n "
                    + "    and "
                    + "    t.BranchId='" + branch_id + "'"
                    + "    group by t.Date,Hours order by t.Date, Hours ";

            ResultSet rst2A = statement.executeQuery(sql2A);

            while (rst2A.next()) {

                System.out.println("----rst2 total-(issued+transsfered)-" + rst2A.getString(4));
                System.out.println("----rst2 total-date-" + rst2A.getString(1));
                String s = rst2A.getString(4);
                if (map.containsKey(s)) {

                    map.get(s).setDate(rst2A.getString(1));
                    map.get(s).setHour(rst2A.getString(3));
                    map.get(s).setTotalTickets(rst2A.getString(2));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();
                    System.out.println("----else -" + rst2A.getString(4));
                    bran.setDate(rst2A.getString(1));
                    bran.setHour(rst2A.getString(3));
                    bran.setTotalTickets(rst2A.getString(2));

                    map.put(s, bran);
                }
            }
            String sql2 = " select served.date,count(served.ticInfo) as tikcount, "
                    + " "
                    + "        sum(served.AvgWaitingTime < served.WaitTime)as afterServed "
                    + "       ,sum(served.AvgWaitingTime > served.WaitTime)as withinServed,"
                    + " served.Hours ,concat(served.date,served.Hours) "
                    + " from ( "
                    + "       SELECT t.Date as date,  CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours \n"
                    + "       ,t.ticketId as ticInfo ,TIMEDIFF(IFNULL(so.StartTime, TIME_FORMAT(NOW(), '%H:%i:%s')),"
                    + "       t.IssuedTime) AS WaitTime "
                    + "       ,b.AvgWaitingTime as AvgWaitingTime\n "
                    + "       from ticket t\n "
                    + "       left join branch b on t.BranchId =b.BranchId \n "
                    + "       left  join servingorder so on t.TicketId = so.ticketId\n "
                    + "       where \n "
                    + "       so.Status!='99' and\n"
                    + "       t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "' "
                    + "        AND t.FromDoc='0' \n "
                    + "       and "
                    + "        t.BranchId='" + branch_id + "'"
                    + "        )served "
                    + "group by served.date,served.Hours order by served.date,served.Hours ";

            ResultSet rst2 = statement.executeQuery(sql2);

            while (rst2.next()) {

                System.out.println("----rst2-" + rst2.getString(6));
                String s = rst2.getString(6);
                if (map.containsKey(s)) {

//                      
                    map.get(s).setServedaftertargetwait(rst2.getString(3));
                    map.get(s).setServedwithintargetwait(rst2.getString(4));
//                   map.get(s).setHour(rst2.getString(5));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();
                    System.out.println("----else -" + rst2.getString(2));
//                    bran.setHour(rst2.getString(5));
                    bran.setServedaftertargetwait(rst2.getString(3));
                    bran.setServedwithintargetwait(rst2.getString(4));
                    map.put(s, bran);
                }
            }
            String sql3 = " select noshow.date,count(ticInfo) ,\n"
                    + "       sum(noshow.AvgWaitingTime < noshow.WaitTime)as afternoshow,\n"
                    + "       sum(noshow.AvgWaitingTime > noshow.WaitTime)as withinnoshow ,noshow.Hours,"
                    + " concat( noshow.date,noshow.Hours) \n"
                    + "         from (\n"
                    + "              SELECT t.Date as date,t.Status as status\n"
                    + "              ,t.ticketId as ticInfo ,"
                    + "              TIMEDIFF(IFNULL(so.StartTime, TIME_FORMAT(NOW(), '%H:%i:%s')),"
                    + "              t.IssuedTime) AS WaitTime "
                    + "              ,b.AvgWaitingTime as AvgWaitingTime ,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours\n"
                    + "              from ticket t\n"
                    + "              left join branch b on t.BranchId =b.BranchId\n"
                    + "              left  join servingorder so on t.TicketId = so.ticketId\n"
                    + "              where\n"
                    + "              t.Status='2' and\n"
                    + "               t.Date >= '" + startdateTxt + "' AND"
                    + "              t.Date <= '" + enddateTxt + "' "
                    + "              AND t.FromDoc='0' \n "
                    + "              and "
                    + "              t.BranchId='" + branch_id + "'"
                    + "            )noshow "
                    + "     group by noshow.date ,noshow.Hours order by noshow.date ,noshow.Hours";

            ResultSet rst3 = statement.executeQuery(sql3);

            while (rst3.next()) {

                System.out.println("----rst3-" + rst3.getString(6));
                String s = rst3.getString(6);
                if (map.containsKey(s)) {

                    map.get(s).setNoshowaftertargetwait(rst3.getString(3));
                    map.get(s).setNoshowwithintargetwait(rst3.getString(4));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();

                    bran.setNoshowaftertargetwait(rst3.getString(3));
                    bran.setNoshowwithintargetwait(rst3.getString(4));
                    map.put(s, bran);
                }
            }
            String sql4 = "SELECT t.date,"
                    + "  TIME_FORMAT(SEC_TO_TIME( ABS( AVG(TIME_TO_SEC(TIMEDIFF(IFNULL(So.EndTime, TIME_FORMAT(NOW(), '%H:%i:%s')),\n"
                    + "  so.StartTime ))))), '%H:%i:%s')\n"
                    + "  AS avgServiceTime ,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours,"
                    + "concat(t.date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00'))as dateHour"
                    + " FROM ticket t\n"
                    + "  left join branch b on t.BranchId =b.BranchId\n"
                    + "  INNER JOIN servingorder so ON t.TicketId = so.TicketId where "
                    + "  t.Date >= '" + startdateTxt + "' AND"
                    + "  t.Date <= '" + enddateTxt + "' "
                    + "  AND t.FromDoc='0' \n "
                    + "  and "
                    + "  t.BranchId='" + branch_id + "'"
                    + "group by t.date,Hours order by t.Date, Hours";

            ResultSet rst4 = statement.executeQuery(sql4);

            while (rst4.next()) {

                System.out.println("----rst4-" + rst4.getString(4));
                String s = rst4.getString(4);
                if (map.containsKey(s)) {

                    map.get(s).setAvgservicetime(rst4.getString(2));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();

                    bran.setAvgservicetime(rst4.getString(2));
                    map.put(s, bran);
                }
            }
            String sql5 = "SELECT t.date,"
                    + "   TIME_FORMAT(SEC_TO_TIME( ABS( AVG(TIME_TO_SEC(TIMEDIFF(IFNULL(So.StartTime, TIME_FORMAT(NOW(), '%H:%i:%s')),\n"
                    + "    t.IssuedTime ))))), '%H:%i:%s')\n"
                    + "   AS avgWaitingTime "
                    + ",CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours,"
                    + "concat(t.date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00'))as dateHour"
                    + " FROM ticket t\n"
                    + "  INNER JOIN servingorder so ON t.TicketId = so.TicketId\n"
                    + "  left join branch b on t.BranchId =b.BranchId\n"
                    + "  WHERE "
                    + "  t.Date >= '" + startdateTxt + "' AND"
                    + "  t.Date <= '" + enddateTxt + "' "
                    + "  AND t.FromDoc='0' \n "
                    + "  and "
                    + "  t.BranchId='" + branch_id + "'"
                    + "group by t.date,Hours order by t.Date, Hours";

            ResultSet rst5 = statement.executeQuery(sql5);

            while (rst5.next()) {

                System.out.println("----rst5-" + rst5.getString(4));
                String s = rst5.getString(4);
                if (map.containsKey(s)) {

                    map.get(s).setAvgwaittime(rst5.getString(2));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();

                    bran.setAvgwaittime(rst5.getString(2));
                    map.put(s, bran);
                }
            }
            String sql6 = "SELECT t.date,TIME_FORMAT(SEC_TO_TIME( ABS( MAX(TIME_TO_SEC(TIMEDIFF(IFNULL(So.EndTime, TIME_FORMAT(NOW(), '%H:%i:%s')),\n"
                    + "    so.StartTime ))))), '%H:%i:%s')\n"
                    + "    AS maxServiceTime "
                    + ",CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours,"
                    + "concat(t.date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00'))as dateHour "
                    + " FROM ticket t\n"
                    + "    INNER JOIN servingorder so ON t.TicketId = so.TicketId\n"
                    + "    left join branch b on t.BranchId =b.BranchId\n"
                    + "    WHERE"
                    + "  t.Date >= '" + startdateTxt + "' AND"
                    + "  t.Date <= '" + enddateTxt + "' "
                    + "  AND t.FromDoc='0' \n "
                    + "  and "
                    + "  t.BranchId='" + branch_id + "'"
                    + " group by t.date,Hours order by t.Date, Hours";

            ResultSet rst6 = statement.executeQuery(sql6);

            while (rst6.next()) {

                System.out.println("----rst6-" + rst6.getString(4));
                String s = rst6.getString(4);
                if (map.containsKey(s)) {

                    map.get(s).setMaxservicetime(rst6.getString(2));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();

                    bran.setMaxservicetime(rst6.getString(2));
                    map.put(s, bran);
                }
            }
            String sql7 = " SELECT t.date,TIME_FORMAT(SEC_TO_TIME( ABS( MAX(TIME_TO_SEC(TIMEDIFF(IFNULL(So.StartTime, TIME_FORMAT(NOW(), '%H:%i:%s')),\n"
                    + " t.IssuedTime ))))), '%H:%i:%s')\n"
                    + " AS maxWaitingTime "
                    + " ,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours,"
                    + "concat(t.date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00'))as dateHour "
                    + " FROM ticket t\n"
                    + " INNER JOIN servingorder so ON t.TicketId = so.TicketId\n"
                    + " left join branch b on t.BranchId =b.BranchId\n"
                    + "  WHERE "
                    + "  t.Date >= '" + startdateTxt + "' AND"
                    + "  t.Date <= '" + enddateTxt + "' "
                    + "  AND t.FromDoc='0' \n "
                    + "  and "
                    + "  t.BranchId='" + branch_id + "'"
                    + " group by t.date,Hours order by t.Date, Hours";

            ResultSet rst7 = statement.executeQuery(sql7);

            while (rst7.next()) {

                System.out.println("----rst7-" + rst7.getString(4));
                String s = rst7.getString(4);
                if (map.containsKey(s)) {

                    map.get(s).setMaxwaittime(rst7.getString(2));

                } else {
                    HourlyBranchSummary bran = new HourlyBranchSummary();

                    bran.setMaxwaittime(rst7.getString(2));
                    map.put(s, bran);
                }
            }
            ArrayList<String> timeTotalWait = new ArrayList<String>();
            ArrayList<String> timeTotalService = new ArrayList<String>();
            SortedSet<String> keys = new TreeSet<>(map.keySet());
            for (String key : keys) {
                 HourlyBranchSummary value = map.get(key);
                int total = 0;
                try {
                    total = Integer.parseInt(value.getTotalTickets());
                } catch (NumberFormatException e) {
                }
                Object row1[] = {value.getDate(), value.getHour(), total, value.getTicketserved(),
                    value.getServedwithintargetwait(), value.getServedaftertargetwait(),
                    value.getNoshowwithintargetwait(), value.getNoshowaftertargetwait(),
                    value.getMaxservicetime(), value.getMaxwaittime(), value.getAvgservicetime(),
                    value.getAvgwaittime()};
                dtm.addRow(row1);
                System.out.println(value.getTotalTickets() + "      getTotalTickets");
                if (value.getAvgwaittime() != null) {
                    timeTotalWait.add(value.getAvgwaittime());
                }
                if (value.getAvgservicetime() != null) {
                    timeTotalService.add(value.getAvgservicetime());
                }
            }
            avgWaitime = getAVGTime(timeTotalWait);
            avgServiceTime = getAVGTime(timeTotalService);
            // String fileRoot = getServletContext().getRealPath("/");
            jrxmlFile = fileRoot + "rptBranchPerfomanceHourly.jrxml";
            System.out.println(jrxmlFile);
            Map<String, Object> params = new HashMap<String, Object>();
            params.put("branchId", branch_id);
            params.put("branchName", branchName);
            params.put("startdateTxt", startdateTxt);
            params.put("enddateTxt", enddateTxt);
            params.put("avgWaitime", avgWaitime);
            params.put("avgServiceTime", avgServiceTime);

            JasperDesign jd = JRXmlLoader.load(jrxmlFile);

            JRTableModelDataSource dataSource = new JRTableModelDataSource(dtm);
            JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFile);

            JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, dataSource);

            if (request.getParameter("PdfView") != null) {

//            return JasperExportManager.exportReportToPdfStream(jasperPrint, outputStream);
                return JasperExportManager.exportReportToPdf(jasperPrint);
//                   byte[] aa1=JasperExportManager.exportReportToPdf(jasperPrint);
//                 response.setContentType("application/pdf");
//                response.setContentLength(aa1.length);
//                ServletOutputStream aas1 = response.getOutputStream();
//                aas1.write(aa1, 0, aa1.length);
//
//                aas1.flush();
//                aas1.close();
//                if (aa1 != null) {
//                    return null;
//                }
            } else if (request.getParameter("ExcelView") != null) {
                JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                ByteArrayOutputStream os = new ByteArrayOutputStream();

                xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
                xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

//                xlsxExporter.exportReport();
                xlsxExporter.exportReport();

                response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
                response.getOutputStream().write(os.toByteArray());
                response.getOutputStream().flush();
                response.getOutputStream().close();
                response.flushBuffer();
                return JasperExportManager.exportReportToPdf(jasperPrint);
            } else if (request.getParameter("Send") != null) {

                byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                ByteArrayOutputStream baos = new ByteArrayOutputStream();
                JasperExportManager.exportReportToPdfStream(jasperPrint, baos);

                DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");

                boolean sessionDebug = false;

                Properties prop = System.getProperties();
                prop.put("mail.smtp.starttls.enable", "true");
                prop.put("mail.smtp.host", sCurrentLine_host);
                prop.put("mail.smtp.port", sCurrentLine_port);
                prop.put("mail.smtp.auth", "true");
                prop.put("mail.smtp.starttls.required", "true");
                java.security.Security.addProvider(new Provider());
                Session mailsession = Session.getDefaultInstance(prop, null);
                mailsession.setDebug(sessionDebug);
                Message msg = new MimeMessage(mailsession);

                MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
                helper.setTo(rc);

                InternetAddress[] CcAddress = branchname.getInternetAddresses(recievercc);
                msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
                helper.setFrom(sCurrentLine_email);
                helper.setSubject("Category Summary Report");
                String text = "Category Summary Report";
                String newline = "";
                while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                    newline += sCurrentLine_txt_email + "\n";
                    String newValue = newline.replace("REPORT_NAME", text);

                    helper.setText(newValue, false);
                }
                helper.addAttachment("Branch perfomance report.pdf", aAttachment);
                Transport transport = mailsession.getTransport("smtp");
                transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);

                transport.sendMessage(msg, msg.getAllRecipients());
                // Transport.send(msg);
                transport.close();

                return JasperExportManager.exportReportToPdf(jasperPrint);
            } else {
                return JasperExportManager.exportReportToPdf(jasperPrint);
            }

        } else {
            jrxmlFile = fileRoot + "emptyBranchPerfomance_4.jrxml";
            JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFile);
            Map<String, Object> params = new HashMap<String, Object>();
            params.put("branchId", branch_id);
            params.put("branchName", branchName);
            params.put("startdateTxt", startdateTxt);
            params.put("enddateTxt", enddateTxt);

            JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
            // return JasperExportManager.exportReportToPdf(jasperPrint);
            // byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);

            if (request.getParameter("PdfView") != null) {
                System.out.println("in empty pdf");
                return JasperExportManager.exportReportToPdf(jasperPrint);

            } else if (request.getParameter("ExcelView") != null) {
                System.out.println("in empty exel");
                JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                ByteArrayOutputStream os = new ByteArrayOutputStream();

                xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
                xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

//                xlsxExporter.exportReport();
                xlsxExporter.exportReport();

                response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
                response.getOutputStream().write(os.toByteArray());
                response.getOutputStream().flush();
                response.getOutputStream().close();
                response.flushBuffer();
                return JasperExportManager.exportReportToPdf(jasperPrint);
            } else if (request.getParameter("Send") != null) {

                byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                ByteArrayOutputStream baos = new ByteArrayOutputStream();
                JasperExportManager.exportReportToPdfStream(jasperPrint, baos);

                DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");

                boolean sessionDebug = false;

                Properties prop = System.getProperties();
                prop.put("mail.smtp.starttls.enable", "true");
                prop.put("mail.smtp.host", sCurrentLine_host);
                prop.put("mail.smtp.port", sCurrentLine_port);
                prop.put("mail.smtp.auth", "true");
                prop.put("mail.smtp.starttls.required", "true");
                java.security.Security.addProvider(new Provider());
                Session mailsession = Session.getDefaultInstance(prop, null);
                mailsession.setDebug(sessionDebug);
                Message msg = new MimeMessage(mailsession);

                MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
                helper.setTo(rc);

                InternetAddress[] CcAddress = getInternetAddresses(recievercc);
                msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
                helper.setFrom(sCurrentLine_email);
                helper.setSubject("Category Summary Report");
                String text = "Category Summary Report";
                String newline = "";
                while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                    newline += sCurrentLine_txt_email + "\n";
                    String newValue = newline.replace("REPORT_NAME", text);

                    helper.setText(newValue, false);
                }

                helper.addAttachment("Category Summary Report.pdf", aAttachment);
                Transport transport = mailsession.getTransport("smtp");
                transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                transport.sendMessage(msg, msg.getAllRecipients());
                transport.close();

                // response.sendRedirect("index.jsp?msg=" + msgs);
                return JasperExportManager.exportReportToPdf(jasperPrint);
            } else {
                System.out.println("in empty else");
                return JasperExportManager.exportReportToPdf(jasperPrint);
            }

        }

    }

    private static String format(long s) {
        if (s < 10) {
            return "0" + s;
        } else {
            return "" + s;
        }
    }

    public static String calculateAverageOfTime(String timeInHHmmss, int divider) {
        String[] split = timeInHHmmss.split(" ");
        long seconds = 0;
        for (String timestr : split) {
            String[] hhmmss = timestr.split(":");
            seconds += Integer.valueOf(hhmmss[0]) * 60 * 60;
            seconds += Integer.valueOf(hhmmss[1]) * 60;
            seconds += Integer.valueOf(hhmmss[2]);
        }
        seconds /= divider;
        long hh = seconds / 60 / 60;
        long mm = (seconds / 60) % 60;
        long ss = seconds % 60;
        return String.format("%02d:%02d:%02d", hh, mm, ss);
    }

    private static String getAVGTime(ArrayList<String> timestampsList) {

        String pt = "1970-01-01-";
        if (!timestampsList.isEmpty()) {
            try {
                final SimpleDateFormat dt = new SimpleDateFormat("yyyy-MM-dd-HH:mm:ss");
                final Calendar sum = Calendar.getInstance();
                sum.setTimeInMillis(0);

                long tm0 = new SimpleDateFormat("yyyy-MM-dd").parse(pt).getTime();

                System.out.println("tm0 = " + tm0);

                for (final String t : timestampsList) {
                    // System.out.println(dt.parse(pt + t).getTime());
                    java.util.Date x;
                    try {
                        x = dt.parse(pt + t);
                        sum.add(Calendar.MILLISECOND, (int) x.getTime());
                        sum.add(Calendar.MILLISECOND, (int) -tm0);
                    } catch (ParseException ex) {
                        Logger.getLogger(BranchPerformanceReport.class.getName()).log(Level.SEVERE, null, ex);
                    }
                    // System.out.println(x.getTime());
                }

                long tm = sum.getTime().getTime();
                System.out.println("tm = " + tm);

                tm = tm / 1000;

                long hh = tm / 3600;
                tm %= 3600;
                long mm = tm / 60;
                tm %= 60;
                long ss = tm;
                String totalWaitime = format(hh) + ":" + format(mm) + ":" + format(ss);

                System.out.println("Totaltime=" + totalWaitime);
                String avgTime = (calculateAverageOfTime(totalWaitime, timestampsList.size()));
                System.out.println("avgtime=" + avgTime);
                return avgTime;
            } catch (ParseException ex) {
                Logger.getLogger(BranchPerformanceReport.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
        return "00:00:00";
    }
}

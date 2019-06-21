/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */package servlet;

import com.sun.net.ssl.internal.ssl.Provider;
import java.io.BufferedReader;
import java.io.ByteArrayOutputStream;
import java.io.FileReader;
import java.io.IOException;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.StringTokenizer;
import javax.activation.DataSource;
import javax.mail.Message;
import javax.mail.Session;
import javax.mail.Transport;
import javax.mail.internet.AddressException;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeMessage;
import javax.mail.util.ByteArrayDataSource;
import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.ServletOutputStream;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import net.sf.jasperreports.engine.JRExporterParameter;
import net.sf.jasperreports.engine.JasperCompileManager;
import net.sf.jasperreports.engine.JasperExportManager;
import net.sf.jasperreports.engine.JasperFillManager;
import net.sf.jasperreports.engine.JasperPrint;
import net.sf.jasperreports.engine.JasperReport;
import net.sf.jasperreports.engine.design.JRDesignQuery;
import net.sf.jasperreports.engine.design.JasperDesign;
import net.sf.jasperreports.engine.export.JRXlsAbstractExporterParameter;
import net.sf.jasperreports.engine.export.ooxml.JRXlsxExporter;
import net.sf.jasperreports.engine.xml.JRXmlLoader;
import org.apache.commons.lang.CharEncoding;
import org.springframework.mail.javamail.MimeMessageHelper;


public class branchname extends HttpServlet {

    protected void processRequest(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException, SQLException {
        response.setContentType("text/html;charset=UTF-8");
        String msgs = "Mail Send Successfully";
        Connection con = null;
        try {
            System.out.println("AAAAA---" + request.getParameter("PdfView"));
            System.out.println("AAAAA---" + request.getParameter("ExcelView"));
            System.out.println("AAAAA---" + request.getParameter("Send"));
            String brad = request.getParameter("rad");

            String reciever = request.getParameter("receiver");
            String recievercc = request.getParameter("receivercc");
            String counId = request.getParameter("coNo");

            System.out.println("coNo---" + request.getParameter("coNo"));
            String[] rc = reciever.split(",");

            if (request.getParameter("SendAll") != null) {

                RequestDispatcher rd = request.getRequestDispatcher("jasper");
                rd.forward(request, response);

            }

            if (brad == null) {
                String msg = "Please Selected Report Name";

                response.sendRedirect("index.jsp?msg=" + msg);

                String u = request.getParameter("btn1");
                if (u.equals("aaa")) {
                }
            }

            SimpleDateFormat dateFormat = new SimpleDateFormat("MM/dd/yyyy");
            SimpleDateFormat dateFormat1 = new SimpleDateFormat("yyyy-MM-dd");

            String email_txt_fileRoot = getServletContext().getRealPath("/");
            String email_txt_jrxmlFile = email_txt_fileRoot + "emailtext.txt";
            FileReader email_txt_fr = new FileReader(email_txt_jrxmlFile);
            BufferedReader email_txt_br = new BufferedReader(email_txt_fr);
            String sCurrentLine_txt_email = null;
            // sCurrentLine_txt_email = email_txt_br.readLine();

            //String v1 = "";
            String email_fileRoot = getServletContext().getRealPath("/");
            String email_jrxmlFile = email_fileRoot + "userEmail.txt";
            FileReader email_fr = new FileReader(email_jrxmlFile);
            BufferedReader email_br = new BufferedReader(email_fr);
            String sCurrentLine_email;
            sCurrentLine_email = email_br.readLine();

            String email_password_fileRoot = getServletContext().getRealPath("/");
            String email_password_jrxmlFile = email_password_fileRoot + "emailPassword.txt";
            FileReader email_password_fr = new FileReader(email_password_jrxmlFile);
            BufferedReader email_password_br = new BufferedReader(email_password_fr);
            String sCurrentLine_email_password;
            sCurrentLine_email_password = email_password_br.readLine();

            String host_fileRoot = getServletContext().getRealPath("/");
            String host_jrxmlFile = host_fileRoot + "smtphost.txt";
            FileReader host_fr = new FileReader(host_jrxmlFile);
            BufferedReader host_br = new BufferedReader(host_fr);
            String sCurrentLine_host;
            sCurrentLine_host = host_br.readLine();

            String port_fileRoot = getServletContext().getRealPath("/");
            String port_jrxmlFile = port_fileRoot + "smtpport.txt";
            FileReader port_fr = new FileReader(port_jrxmlFile);
            BufferedReader port_br = new BufferedReader(port_fr);
            String sCurrentLine_port;
            sCurrentLine_port = port_br.readLine();

            String ip_fileRoot = getServletContext().getRealPath("/");
            String ip_jrxmlFile = ip_fileRoot + "ip.txt";
            FileReader ip_fr = new FileReader(ip_jrxmlFile);
            BufferedReader ip_br = new BufferedReader(ip_fr);
            String sCurrentLine;
            sCurrentLine = ip_br.readLine();

            String password_fileRoot = getServletContext().getRealPath("/");
            String password_jrxmlFile = password_fileRoot + "password.txt";
            FileReader password_fr = new FileReader(password_jrxmlFile);
            BufferedReader password_br = new BufferedReader(password_fr);
            String sCurrentLine1;
            sCurrentLine1 = password_br.readLine();

            String ip_fileRoot_db = getServletContext().getRealPath("/");
            String ip_jrxmlFile_db = ip_fileRoot_db + "db.txt";
            FileReader ip_fr_db = new FileReader(ip_jrxmlFile_db);
            BufferedReader ip_br_db = new BufferedReader(ip_fr_db);
            String sCurrentDB;
            sCurrentDB = ip_br_db.readLine();

            /**
             * Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
             * con = DriverManager.getConnection("jdbc:sqlserver://" +
             * sCurrentLine + ";DatabaseName=QMS_New", "sa", sCurrentLine1);
             *
             */
            try {
                Class.forName("com.mysql.jdbc.Driver");
                //String dbURL = "jdbc:mysql://" + sCurrentLine + "/ho_qms";
                String dbURL = "jdbc:mysql://" + sCurrentLine + "/" + sCurrentDB + "";
                //  String dbURL = "jdbc:mysql://"+APIURLHelper.getBaseUrl()+"/customer_license";
                System.out.println(dbURL);

                con = (Connection) DriverManager.getConnection(dbURL, "root", sCurrentLine1);

            } catch (SQLException e) {
                e.printStackTrace();
                System.out.println("not connected");
            }

            String branch_id = request.getParameter("branchId");
            String startDate = request.getParameter("startDate");
            String endDate = request.getParameter("endDate");
            String counter_id = counId;

            String startdateTxt = null;
            String enddateTxt = null;
            Date d1 = null;
            Date d2 = null;
            if (!(startDate == null || startDate.isEmpty()) && !(endDate == null || endDate.isEmpty())) {
                d1 = dateFormat.parse(startDate);
                d2 = dateFormat.parse(endDate);
                startdateTxt = dateFormat1.format(d1);
                enddateTxt = dateFormat1.format(d2);
            }

            String sqlBranch = "SELECT Branch FROM branch WHERE BranchId=" + branch_id + "";
            Statement st = con.createStatement();
            ResultSet rs = st.executeQuery(sqlBranch);

            String branchName = "";
            if (rs.next()) {
                branchName = rs.getString(1);
            }
            String counterNo = "";
            if (counter_id != null || !counter_id.isEmpty()) {
                String sqlCounter = "SELECT CounterNo FROM counter WHERE CounterId=" + counter_id + "";
                Statement st2 = con.createStatement();
                ResultSet rs2 = st.executeQuery(sqlCounter);
                if (rs2.next()) {
                    counterNo = rs2.getString(1);
                }
            }

            Map<String, Object> params = new HashMap<String, Object>();
            params.put("branchId", Integer.parseInt(branch_id));
            params.put("branchName", branchName);
            params.put("startdateTxt", startdateTxt);
            params.put("enddateTxt", enddateTxt);
            params.put("counterNo", counterNo);

            if (brad.equals("branchperfomance")) {
                //testing
                BranchPerformanceReport a = new BranchPerformanceReport();
                byte[] aa1 = a.report(Integer.parseInt(branch_id), branchName, startdateTxt, enddateTxt, con, getServletContext().getRealPath("/"), request, response, sCurrentLine_host, sCurrentLine_port, sCurrentLine_email_password, sCurrentLine_email, sCurrentLine_txt_email);
                //end testing
                System.out.println("=============================" + aa1);
                response.setContentType("application/pdf");
                response.setContentLength(aa1.length);
                ServletOutputStream aas1 = response.getOutputStream();
                aas1.write(aa1, 0, aa1.length);

                aas1.flush();
                aas1.close();
                if (aa1 != null) {
                    return;
                }

//                String fileRoot = getServletContext().getRealPath("/");
//                String jrxmlFile = fileRoot + "rptBranchperfomance.jrxml";
//                String jrxmlFileempty = fileRoot + "emptyBranchPerfomance.jrxml";
//
//                String qrl = "SELECT * FROM ( SELECT t.Date, COUNT(t.TicketNo) AS totaltickets \n"
//                        //                        + ", (SELECT COUNT(tc.TicketNo) FROM ticket tc WHERE tc.Status= 4 AND tc.Date >= '" + startdateTxt + "' AND tc.Date <= '" + enddateTxt + "' AND tc.BranchId = '" + branch_id + "') AS totalServedtickets,\n"
//                        //                        + " (SELECT COUNT(tk.TicketNo) FROM ticket tk WHERE tk.Status= 3 AND tk.Date >= '" + startdateTxt + "' AND tk.Date <= '" + enddateTxt + "' AND tk.BranchId = '" + branch_id + "') AS totalnoshow\n"
//                        + " FROM ticket t\n"
//                        + " WHERE 1=1";
//
//                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
//                    qrl += " AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
//                }
//
//                qrl += " AND t.BranchId = '" + branch_id + "'  AND  FromDoc = 0 ) AS branchPerformance WHERE Date IS NOT NULL ";
//
//                Statement st1 = con.createStatement();
//                ResultSet rs1 = st1.executeQuery(qrl);
//
//                boolean val = rs1.next();
//                if (val == false) {
//                    if (request.getParameter("PdfView") != null) {
//
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        response.setContentType("application/pdf");
//                        response.setContentLength(aa.length);
//                        ServletOutputStream aas = response.getOutputStream();
//                        aas.write(aa, 0, aa.length);
//
//                        aas.flush();
//                        aas.close();
//                    } else if (request.getParameter("ExcelView") != null) {
//
//                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
//                        ByteArrayOutputStream os = new ByteArrayOutputStream();
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
//                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
//
//                        xlsxExporter.exportReport();
//                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
//                        response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
//                        response.getOutputStream().write(os.toByteArray());
//                        response.getOutputStream().flush();
//                        response.getOutputStream().close();
//                        response.flushBuffer();
//                    } else if (request.getParameter("Send") != null) {
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        ByteArrayOutputStream baos = new ByteArrayOutputStream();
//                        JasperExportManager.exportReportToPdfStream(jasperPrint, baos);
//
//                        DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");
//
//                        boolean sessionDebug = false;
//
//                        Properties prop = System.getProperties();
//                        prop.put("mail.smtp.starttls.enable", "true");
//                        prop.put("mail.smtp.host", sCurrentLine_host);
//                        prop.put("mail.smtp.port", sCurrentLine_port);
//                        prop.put("mail.smtp.auth", "true");
//                        prop.put("mail.smtp.starttls.required", "true");
//                        java.security.Security.addProvider(new Provider());
//                        Session mailsession = Session.getDefaultInstance(prop, null);
//                        mailsession.setDebug(sessionDebug);
//                        Message msg = new MimeMessage(mailsession);
//
//                        MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
//                        helper.setTo(rc);
//
//                        InternetAddress[] CcAddress = getInternetAddresses(recievercc);
//                        msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
//
//                        helper.setFrom(sCurrentLine_email);
//                        helper.setSubject("Branch perfomance report");
//                        String text = "Branch perfomance report";
//
//                        String newline = "";
//                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {
//
//                            newline += sCurrentLine_txt_email + "\n";
//                            String newValue = newline.replace("REPORT_NAME", text);
//
//                            helper.setText(newValue, false);
//
//                        }
//
//                        helper.addAttachment("Branch perfomance report.pdf", aAttachment);
//                        Transport transport = mailsession.getTransport("smtp");
//                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
//                        transport.sendMessage(msg, msg.getAllRecipients());
//                        transport.close();
//
//                    }
//
//                } else {
//
//                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
//                    JRDesignQuery query = new JRDesignQuery();
//                    query.setText(qrl);
//                    jd.setQuery(query);
//                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
//                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                    if (request.getParameter("PdfView") != null) {
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        response.setContentType("application/pdf");
//                        response.setContentLength(aa.length);
//                        ServletOutputStream aas = response.getOutputStream();
//
//                        aas.write(aa, 0, aa.length);
//                        aas.flush();
//
//                        aas.close();
//
//                    } else if (request.getParameter("ExcelView") != null) {
//
//                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
//                        ByteArrayOutputStream os = new ByteArrayOutputStream();
//                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
//                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
//
//                        xlsxExporter.exportReport();
//                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
//                        response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
//                        response.getOutputStream().write(os.toByteArray());
//                        response.getOutputStream().flush();
//                        response.getOutputStream().close();
//                        response.flushBuffer();
//
//                    } else if (request.getParameter("Send") != null) {
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        ByteArrayOutputStream baos = new ByteArrayOutputStream();
//                        JasperExportManager.exportReportToPdfStream(jasperPrint, baos);
//
//                        DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");
//                        boolean sessionDebug = false;
//
//                        Properties prop = System.getProperties();
//                        prop.put("mail.smtp.starttls.enable", "true");
//                        prop.put("mail.smtp.host", sCurrentLine_host);
//                        prop.put("mail.smtp.port", sCurrentLine_port);
//                        prop.put("mail.smtp.auth", "true");
//                        prop.put("mail.smtp.starttls.required", "true");
//                        java.security.Security.addProvider(new Provider());
//                        Session mailsession = Session.getDefaultInstance(prop, null);
//                        mailsession.setDebug(sessionDebug);
//                        Message msg = new MimeMessage(mailsession);
//
//                        MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
//                        helper.setTo(rc);
//
//                        InternetAddress[] CcAddress = getInternetAddresses(recievercc);
//                        msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
//
//                        helper.setFrom(sCurrentLine_email);
//                        helper.setSubject("Branch perfomance report");
//                        String text = "Branch perfomance report";
//
//                        String newline = "";
//                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {
//
//                            newline += sCurrentLine_txt_email + "\n";
//                            String newValue = newline.replace("REPORT_NAME", text);
//
//                            helper.setText(newValue, false);
//
//                        }
//
//                        helper.addAttachment("Branch perfomance report.pdf", aAttachment);
//                        Transport transport = mailsession.getTransport("smtp");
//                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
//
//                        transport.sendMessage(msg, msg.getAllRecipients());
//
//                    }
//                }
            }
            if (brad.equals("hourlybranchperfomance")) {
                
                
                HourlyBranchSummaryReport a = new HourlyBranchSummaryReport();
                byte[] aa1 = a.report(Integer.parseInt(branch_id), branchName, startdateTxt, enddateTxt, con, getServletContext().getRealPath("/"), request, response, sCurrentLine_host, sCurrentLine_port, sCurrentLine_email_password, sCurrentLine_email, sCurrentLine_txt_email);
                //end testing
                System.out.println("=============================" + aa1);
                response.setContentType("application/pdf");
                response.setContentLength(aa1.length);
                ServletOutputStream aas1 = response.getOutputStream();
                aas1.write(aa1, 0, aa1.length);

                aas1.flush();
                aas1.close();
                if (aa1 != null) {
                    return;
                }

//                String fileRoot = getServletContext().getRealPath("/");
//                String jrxmlFile = fileRoot + "HourlyBranchPerfomance.jrxml";
//                String jrxmlFileempty = fileRoot + "emptyHourlyBranchPerfomance.jrxml";
//
//                String qrl = "SELECT t.Date,CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00') AS Hours, COUNT(t.TicketNo) AS totaltickets, \n"
//                        + " (SELECT COUNT(tc.TicketNo) FROM ticket tc inner join servingorder so on tc.TicketId=so.ticketId WHERE tc.Status= 4 AND tc.Date >= '" + startdateTxt + "' AND tc.Date <= '" + enddateTxt + "' AND tc.BranchId = '" + branch_id + "' and CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00')=CONCAT(HOUR(tc.IssuedTime), ':00-', HOUR(tc.IssuedTime)+1, ':00') AND Date IS NOT NULL group by hour(Hours))\n"
//                        + "AS totalServedtickets,\n"
//                        + " (SELECT COUNT(tk.TicketNo) FROM ticket tk WHERE tk.Status= 3 AND tk.Date >= '" + startdateTxt + "' AND tk.Date <= '" + enddateTxt + "' AND tk.BranchId = '" + branch_id + "' AND Date IS NOT NULL group by hour(Hours) and CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00')=CONCAT(HOUR(tk.IssuedTime), ':00-', HOUR(tk.IssuedTime)+1, ':00')) AS totalnoshow,\n"
//                        + " (SELECT  MAX(SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime, so.StartTime))))) FROM ticket tm  INNER JOIN servingorder so ON so.ticketId=tm.TicketId where CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00')=CONCAT(HOUR(tm.IssuedTime), ':00-', HOUR(tm.IssuedTime)+1, ':00') AND tm.Date >= '" + startdateTxt + "' AND tm.Date <= '" + enddateTxt + "' AND tm.BranchId = '" + branch_id + "') as maxwaittime,"
//                        + "(SELECT MAX(SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(so.StartTime, so.EndTime)))))  FROM ticket ts  INNER JOIN servingorder so ON so.ticketId=ts.TicketId where CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00')=CONCAT(HOUR(ts.IssuedTime), ':00-', HOUR(ts.IssuedTime)+1, ':00')  AND ts.Date >= '" + startdateTxt + "' AND ts.Date <= '" + enddateTxt + "' AND ts.BranchId = '" + branch_id + "') as maxservicetime,"
//                        + "(Select TIME_FORMAT(SEC_TO_TIME(ABS(avg(timestampdiff(SECOND, ta.IssuedTime, so.StartTime)))), '%H:%i:%s') from ticket ta\n"
//                        + "					   inner join servingorder so on ta.TicketId=so.ticketId where CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00')=CONCAT(HOUR(ta.IssuedTime), ':00-', HOUR(ta.IssuedTime)+1, ':00')) AS AvgWaitingTime,"
//                        + "(Select TIME_FORMAT(SEC_TO_TIME(ABS(avg(timestampdiff(SECOND, so.StartTime, so.EndTime)))), '%H:%i:%s') from ticket tas\n"
//                        + "					   inner join servingorder so on tas.TicketId=so.ticketId where CONCAT(HOUR(t.IssuedTime), ':00-', HOUR(t.IssuedTime)+1, ':00')=\n"
//                        + "					   CONCAT(HOUR(tas.IssuedTime), ':00-', HOUR(tas.IssuedTime)+1, ':00') ) AS AvgServiceTime"
//                        + " FROM ticket t\n"
//                        + " WHERE 1=1";
//
//                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
//                    qrl += " AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
//                }
//
//                qrl += " AND t.BranchId = '" + branch_id + "' AND Date IS NOT NULL group by hour(t.IssuedTime)";
//
//                /* String qrl = "SELECT        TOP (1000) Date, totaltickets, totalServedtickets, totalnoshow, BranchId\n"
//                        + "FROM            BranchPerfomanceReport where 1=1";
//
//                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
//                    qrl += " AND Date >=CONVERT(DATETIME, '" + startdateTxt + "', 102) AND Date <=CONVERT(DATETIME, '" + enddateTxt + "', 102)";
//                }
//                qrl += "AND BranchId = '" + branch_id + "'";*/
//                Statement st1 = con.createStatement();
//                ResultSet rs1 = st1.executeQuery(qrl);
//
//                boolean val = rs1.next();

//                if (val == false) {
//                    if (request.getParameter("PdfView") != null) {
//
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        response.setContentType("application/pdf");
//                        response.setContentLength(aa.length);
//
//                        ServletOutputStream aas = response.getOutputStream();
//                        aas.write(aa, 0, aa.length);
//
//                        aas.flush();
//                        aas.close();
//                    } else if (request.getParameter("ExcelView") != null) {
//
//                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
//                        ByteArrayOutputStream os = new ByteArrayOutputStream();
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
//                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
//
//                        xlsxExporter.exportReport();
//                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
//                        response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
//                        response.getOutputStream().write(os.toByteArray());
//                        response.getOutputStream().flush();
//                        response.getOutputStream().close();
//                        response.flushBuffer();
//                    } else if (request.getParameter("Send") != null) {
//
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        ByteArrayOutputStream baos = new ByteArrayOutputStream();
//                        JasperExportManager.exportReportToPdfStream(jasperPrint, baos);
//
//                        DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");
//
//                        boolean sessionDebug = false;
//
//                        Properties prop = System.getProperties();
//                        prop.put("mail.smtp.starttls.enable", "true");
//                        prop.put("mail.smtp.host", sCurrentLine_host);
//                        prop.put("mail.smtp.port", sCurrentLine_port);
//                        prop.put("mail.smtp.auth", "true");
//                        prop.put("mail.smtp.starttls.required", "true");
//                        java.security.Security.addProvider(new Provider());
//                        Session mailsession = Session.getDefaultInstance(prop, null);
//                        mailsession.setDebug(sessionDebug);
//                        Message msg = new MimeMessage(mailsession);
//
//                        MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
//                        helper.setTo(rc);
//
//                        InternetAddress[] CcAddress = getInternetAddresses(recievercc);
//                        msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
//
//                        helper.setFrom(sCurrentLine_email);
//                        helper.setSubject("Branch perfomance report");
//                        String text = "Branch perfomance report";
//
//                        String newline = "";
//                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {
//
//                            newline += sCurrentLine_txt_email + "\n";
//                            String newValue = newline.replace("REPORT_NAME", text);
//
//                            helper.setText(newValue, false);
//
//                        }
//
//                        helper.addAttachment("Branch perfomance report.pdf", aAttachment);
//                        Transport transport = mailsession.getTransport("smtp");
//                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
//                        transport.sendMessage(msg, msg.getAllRecipients());
//                        transport.close();
//
//                        // response.sendRedirect("index.jsp?msg=" + msgs);
//                    }
//
//                } else {
//
//                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
//                    JRDesignQuery query = new JRDesignQuery();
//                    query.setText(qrl);
//                    jd.setQuery(query);
//                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
//                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                    if (request.getParameter("PdfView") != null) {
////                        response.setHeader("Content-Disposition", "attachment;filename=\""
////                                + "sss" + ".pdf\"");
////                        response.setHeader("Content-Disposition", "inline; filename=Here is the Amazing PDF");
//
////                        response.setHeader("Content-Type", "application/pdf");
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        response.setContentType("application/pdf");
//                        response.setContentLength(aa.length);
//
//                        ServletOutputStream aas = response.getOutputStream();
//
//                        aas.write(aa, 0, aa.length);
//                        aas.flush();
//
//                        aas.close();
//
//                    } else if (request.getParameter("ExcelView") != null) {
//
//                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
//                        ByteArrayOutputStream os = new ByteArrayOutputStream();
//                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
//                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
//
//                        xlsxExporter.exportReport();
//                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
//                        response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
//                        response.getOutputStream().write(os.toByteArray());
//                        response.getOutputStream().flush();
//                        response.getOutputStream().close();
//                        response.flushBuffer();
//
//                    } else if (request.getParameter("Send") != null) {
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        ByteArrayOutputStream baos = new ByteArrayOutputStream();
//                        JasperExportManager.exportReportToPdfStream(jasperPrint, baos);
//
//                        DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");
//                        boolean sessionDebug = false;
//
//                        Properties prop = System.getProperties();
//                        prop.put("mail.smtp.starttls.enable", "true");
//                        prop.put("mail.smtp.host", sCurrentLine_host);
//                        prop.put("mail.smtp.port", sCurrentLine_port);
//                        prop.put("mail.smtp.auth", "true");
//                        prop.put("mail.smtp.starttls.required", "true");
//                        java.security.Security.addProvider(new Provider());
//                        Session mailsession = Session.getDefaultInstance(prop, null);
//                        mailsession.setDebug(sessionDebug);
//                        Message msg = new MimeMessage(mailsession);
//
//                        MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
//                        helper.setTo(rc);
//
//                        InternetAddress[] CcAddress = getInternetAddresses(recievercc);
//                        msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
//
//                        helper.setFrom(sCurrentLine_email);
//                        helper.setSubject("Branch perfomance report");
//                        String text = "Branch perfomance report";
//
//                        String newline = "";
//                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {
//
//                            newline += sCurrentLine_txt_email + "\n";
//                            String newValue = newline.replace("REPORT_NAME", text);
//
//                            helper.setText(newValue, false);
//
//                        }
//
//                        helper.addAttachment("Branch perfomance report.pdf", aAttachment);
//                        Transport transport = mailsession.getTransport("smtp");
//                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
//
//                        transport.sendMessage(msg, msg.getAllRecipients());
//                        // Transport.send(msg);
//                        transport.close();
//
//                        // response.sendRedirect("index.jsp?msg=" + msgs);
//                    }
//                }

                //response.sendRedirect("index.jsp");
            } //branch wise exception
            else if (brad.equals("branchwiseexception")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "BranchWiseException_1.jrxml";
                String jrxmlFileempty = fileRoot + "emptyBranchWiseException_1.jrxml";

                String qrl = "SELECT b.branch,(select COUNT(co.counterid) from counter co INNER JOIN branch b on co.BranchId=b.BranchId) as noofcounters,"
                        + "(select COUNT(co.counterid) from counter co INNER JOIN operationlogin op on co.CounterId=op.CounterId and op.LogInStatus=1 INNER JOIN branch b on b.BranchId=co.BranchId) as activecounters,\n"
                        + " (select COUNT(t.ticketid) from ticket t INNER JOIN servingorder so on t.TicketId=so.ticketId INNER JOIN category cat ON t.BranchId=cat.BranchId INNER JOIN branch b on b.BranchId=t.branchid and SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime,ifnull(so.StartTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end))))) >cat.WaitTime and cat.CategoryId=t.CategoryId AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "') AS WTExceptions,\n"
                        + " (select COUNT(t.ticketid) from ticket t INNER JOIN servingorder so on t.TicketId=so.ticketId INNER JOIN category cat ON t.BranchId=cat.BranchId inner join branch b on b.BranchId=t.branchid and SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(ifnull(so.EndTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end),so.StartTime))))>cat.servicetime AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "')as STExceptions,\n"
                        //+ " MAX(SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime,so.StartTime))))) as maxwaittime,\n"
                        +"  TIME_FORMAT(SEC_TO_TIME(max(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime,ifnull(so.StartTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end)))))), '%H:%i:%s')  as maxwaittime,"
                        + "  TIME_FORMAT(SEC_TO_TIME(max(ABS(TIME_TO_SEC(TIMEDIFF(so.StartTime,ifnull(so.EndTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end)))))),'%H:%i:%s')  as maxservicetime\n,"
                        + " '0' as queueSize, '0' as maxQueueSize "
                        + " FROM branch b INNER JOIN counter co on b.BranchId=co.BranchId\n"
                        + " INNER JOIN servingorder so on co.CounterId= so.CounterId INNER JOIN ticket t on t.TicketId=so.TicketId\n"
                        + " INNER JOIN category cat on t.CategoryId=cat.CategoryId where 1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
                }

//                    qrl += " AND t.BranchId = '"+ branch_id +"'  ) AS branchPerformance WHERE Date IS NOT NULL";

                /* String qrl = "SELECT        TOP (1000) Date, totaltickets, totalServedtickets, totalnoshow, BranchId\n"
                        + "FROM            BranchPerfomanceReport where 1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND Date >=CONVERT(DATETIME, '" + startdateTxt + "', 102) AND Date <=CONVERT(DATETIME, '" + enddateTxt + "', 102)";
                }
                qrl += "AND BranchId = '" + branch_id + "'";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();
                System.out.println("ppppppp-----"+rs1.getString(1));
                if (!val || rs1.getString(1) == null) {
                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);

                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Branch perfomance report");
                        String text = "Branch perfomance report";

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
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();

                        aas.write(aa, 0, aa.length);
                        aas.flush();

                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "BranchPerfomnce.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=BranchPerfomnce.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();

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
                        helper.setSubject("Branch perfomance report");
                        String text = "Branch perfomance report";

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

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

                //response.sendRedirect("index.jsp");
            } else if (brad.equals("ticketdetails")) {

                System.out.println(startDate + "--" + endDate);
                System.out.println(startdateTxt + "--" + enddateTxt);
                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "TicketDetails_1.jrxml";
                String jrxmlFileempty11 = fileRoot + "emptyTicketDetails_1.jrxml";

                String qrl = " SELECT CONVERT(TicketNo,UNSIGNED INTEGER) AS tn, "
                        + " TicketNo,TicketId, IssuedTime AS issuetime, "
                        + " StartTime AS calltime, REPLACE(ServiceTime,'-','') "
                        + " as ServiceTime, waittime, ADDTIME(ServiceTime, WaitTime) AS totaltime "
                        + " ,ADDTIME(WaitTime, StartTime) AS closetime, Category, CounterNo, "
                        + " Username,Status, Date, BranchId ,step1.mobile as mobileNo,step1.displayName as feedback \n "
                        + "   FROM (SELECT fb.mobile,fm.displayName ,t.TicketNo,t.TicketId, t.IssuedTime,so.StartTime, "
                        //                        + "TIME_FORMAT(SEC_TO_TIME(ABS(avg(timestampdiff(SECOND, so.StartTime, so.EndTime)))), '%H:%i:%s') AS ServiceTime,"
                        //                        + " TIMEDIFF(so.StartTime,t.IssuedTime) AS WaitTime, "
                        + " TIME_FORMAT(SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF( ifnull(so.EndTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end),so.StartTime)))), '%H:%i:%s') AS ServiceTime,\n"
                        + " TIME_FORMAT(SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime,ifnull(so.StartTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end))))), '%H:%i:%s') AS WaitTime,"
                        + " c.Category, co.CounterNo, u.Username,CASE so.Status when 0 then 'waiting' when 1 then 'serving' "
                        + " when 2 then 'a' when 3 then 'b' when 4 then 'served' else '' end as Status, t.Date, t.BranchId \n "
                        + "   FROM ticket t \n"
                        + "   INNER JOIN servingorder so ON t.TicketId = so.ticketId \n"
                        + "   INNER JOIN category c ON t.OriginalCateogryId = c.CategoryId \n"
                        + "   INNER JOIN counter co ON so.CounterId = co.CounterId \n"
                        + "   INNER JOIN users u ON so.UserId = u.UserId \n"
                        + "   LEFT  JOIN feedback fb ON so.id=fb.servingOrderId \n"
                        + " LEFT JOIN feedbackmodal fm ON fb.modalId=fm.id \n"
                        + "       WHERE 1=1 AND  so.Status!='99' ";
                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND t.Date between '" + startdateTxt + "' AND '" + enddateTxt + "'";
                }

//"         AND t.Date <= '2018-03-14' AND t.Date >= '2018-03-07'\n" +
                qrl += "        AND t.BranchId = " + branch_id + ") step1 ORDER BY DATE,tn ASC";

                System.out.println(qrl);

                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "TicketDetails.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=TicketDetails.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Ticket Details report");
                        String text = "Ticket Details report";

                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Ticket Details report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {
                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "TicketDetails.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=TicketDetails.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Ticket Details report");
                        String text = "Ticket Details report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Ticket Details report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

            } else if (brad.equals("transferticketdetails")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "TransferTicketDetails.jrxml";
                String jrxmlFileempty11 = fileRoot + "emptyTransferTicketDetails.jrxml";

                String qrl = "SELECT t.ticketid,t.date,t.ticketno,so.StartTime,cat.Category as transfercategory ,\n"
                        + "(SELECT ts.categoryid from ticket ts where ts.TicketId=t.OriginalTicketId) as a,(select category from category where categoryid=a) as orgcat,\n"
                        + "\n"
                        + "t.CategoryId as transferdCatID,so.UserId,u.Username,so.CounterId,co.CounterName,t.TransferType from ticket t "
                        + "inner join servingorder so on so.ticketId=t.OriginalTicketId "
                        + "inner join category cat on cat.CategoryId=t.OriginalCateogryId "
                        + "inner join users u on u.UserId=so.UserId "
                        + "inner join counter co on co.CounterId=so.CounterId where t.transfertype<>''";
                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
                }

//"         AND t.Date <= '2018-03-14' AND t.Date >= '2018-03-07'\n" +
                qrl += "        AND t.BranchId = " + branch_id + " ORDER BY DATE,ticketno ASC";

                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "TicketDetails.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=TicketDetails.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Ticket Details report");
                        String text = "Ticket Details report";

                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Ticket Details report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {
                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "TicketDetails.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=TicketDetails.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Ticket Details report");
                        String text = "Ticket Details report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Ticket Details report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

            } else if (brad.equals("noshowticket")) {
                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "rptNoShowTicket.jrxml";
                String jrxmlFileemptynw = fileRoot + "emptyNoShow.jrxml";

                String qrl = " SELECT t.Date, t.TicketNo, cat.Category, co.CounterNo, TIME(t.IssuedTime) AS issuetime, b.Branch "
                        + " FROM ticket t "
                        + " INNER JOIN branch b ON t.BranchId = b.BranchId"
                        + " INNER JOIN category cat ON t.CategoryId = cat.CategoryId "
                        + " INNER JOIN noshow so ON t.TicketId= so.TicketId "
                        + " INNER JOIN counter co ON so.CounterId = co.CounterId "
                        + " WHERE  1=1 AND t.Status = 2 ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
                }

                qrl += " AND t.BranchId = " + branch_id + "  ORDER BY Date ASC";

                /*String qrl = "SELECT Date, TicketNo, BranchId, CONVERT(time(0), IssuedTime) as issuetime , Category, Branch, CounterNo\n"
                        + "FROM NoShowTicketsReport\n"
                        + "WHERE  1=1  ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND (Date >=CONVERT(Date, '" + startdateTxt + "', 102) AND Date <=CONVERT(Date, '" + enddateTxt + "', 102))";

                }

                qrl += "AND  (BranchId = '" + branch_id + "') ORDER BY Date ASC";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {
                    System.out.println("nottt");
                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileemptynw);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);

                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();

                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileemptynw);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "noshowticket.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Noshowticket.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileemptynw);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("No ShowTickets Report");
                        String text = "No ShowTickets Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("No ShowTickets Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        //response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);

                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "noshowticket.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Noshowticket.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("No ShowTickets Report");
                        String text = "No ShowTickets Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("No ShowTickets Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                }

            } else if (brad.equals("categorysummary")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "CategorySummary.jrxml";
                String jrxmlFileempty = fileRoot + "emptyCategorySummary.jrxml";

                String qrl = "SELECT b.Branch,t.Date, cat.Category, COUNT(t.TicketNo) AS TotalTicketIssued, "
                        + " (SELECT COUNT(t.TicketNo) WHERE t.Status = 4 AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "' ) AS TotalTicketsServed, "
                        + " TIME_FORMAT(SEC_TO_TIME(ABS(avg(timestampdiff(SECOND, t.IssuedTime, so.StartTime)))), '%H:%i:%s') AS AvgWaitingTime, "
                        + " TIME_FORMAT(SEC_TO_TIME(ABS(avg(timestampdiff(SECOND, so.StartTime, so.EndTime)))), '%H:%i:%s') AS AvgServiceTime,"
                        + " (select COUNT(t.ticketid)\n"
                        + "from ticket t INNER JOIN servingorder so on t.TicketId=so.ticketId\n"
                        + " INNER JOIN category cat ON t.BranchId=cat.BranchId\n"
                        + " where b.BranchId=t.branchid and cat.CategoryId=t.CategoryId and\n"
                        + " SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(so.EndTime,so.StartTime))))>cat.servicetime "
                        + "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "') AS STExceptions, "
                        + " (select COUNT(t.ticketid)\n"
                        + "from ticket t INNER JOIN servingorder so on t.TicketId=so.ticketId\n"
                        + "INNER JOIN category cat ON t.BranchId=cat.BranchId where\n"
                        + "t.BranchId=b.BranchId and   cat.CategoryId=t.CategoryId  and  SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime,so.StartTime))))\n"
                        + ">cat.WaitTime AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "') AS WTExceptions  "
                        + " FROM ticket t INNER JOIN category cat ON cat.CategoryId = t.CategoryId "
                        + " LEFT JOIN servingorder so ON t.TicketId = so.ticketId "
                        + "INNER JOIN branch b ON cat.BranchId=b.BranchId"
                        + " WHERE  (Date IS NOT NULL) AND 1=1 ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
                }

                // AND t.Date >= '2018-03-01' AND t.Date <= '2018-03-28'       
                qrl += "  GROUP BY cat.Category  ORDER BY Date, Category ASC";

                /* String qrl = "SELECT Date, TotalTicketIssued, TotalTicketsServed, Category, AvgWaitingTime, AvgServiceTime, STExceptions, WTExceptions, BranchId\n"
                        + "FROM CategorySummaryReport\n"
                        + "WHERE  (Date IS NOT NULL) AND 1=1 ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND (Date >=CONVERT(Date, '" + startdateTxt + "', 102) AND Date <=CONVERT(Date, '" + enddateTxt + "', 102))";
                }
                qrl += "AND (BranchId = " + branch_id + ") ORDER BY Date,Category ASC";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);
                System.out.println(qrl);
                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "categorysummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Categorysummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                    }

                } else {
                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "categorysummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Categorysummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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

                        //  response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                }

            } else if (brad.equals("categorysummaryall")) {

                CategorySummaryAllReport a = new CategorySummaryAllReport();
                byte[] aa1 = a.report(Integer.parseInt(branch_id), branchName, startdateTxt, enddateTxt, con, getServletContext().getRealPath("/"), request, response, sCurrentLine_host, sCurrentLine_port, sCurrentLine_email_password, sCurrentLine_email, sCurrentLine_txt_email);
                //end testing
                System.out.println("=============================" + aa1);
                response.setContentType("application/pdf");
                response.setContentLength(aa1.length);
                ServletOutputStream aas1 = response.getOutputStream();
                aas1.write(aa1, 0, aa1.length);

                aas1.flush();
                aas1.close();
                if (aa1 != null) {
                    return;
                }

//                String fileRoot = getServletContext().getRealPath("/");
//                String jrxmlFile = fileRoot + "CategorySummary_1.jrxml";
//                String jrxmlFileempty = fileRoot + "emptyCategorySummary_1.jrxml";
//
//                String qrl = "SELECT  t.Date, cat.Category, COUNT(t.TicketNo) AS TotalTicketIssued, "
//                        + " (SELECT COUNT(t.TicketNo) WHERE t.Status = 4 AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "' ) AS TotalTicketsServed, "
//                        + " TIME_FORMAT(SEC_TO_TIME(ABS(avg(TIMEDIFF( t.IssuedTime, so.StartTime)))), '%H:%i:%s') AS AvgWaitingTime, "
//                        + " TIME_FORMAT(SEC_TO_TIME(ABS(avg(TIMEDIFF( so.StartTime, so.EndTime)))), '%H:%i:%s') AS AvgServiceTime,"
//                        + "(select COUNT(t.ticketid)\n"
//                        + "from ticket t INNER JOIN servingorder so on t.TicketId=so.ticketId\n"
//                        + " INNER JOIN category cat ON t.BranchId=cat.BranchId\n"
//                        + " where b.BranchId=t.branchid and cat.CategoryId=t.CategoryId and so.Status!='99' and\n"
//                        + " SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(so.EndTime,so.StartTime))))>cat.servicetime "
//                        + "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "') AS STExceptions,"
//                        + " (select COUNT(t.ticketid)\n"
//                        + "from ticket t INNER JOIN servingorder so on t.TicketId=so.ticketId\n"
//                        + "INNER JOIN category cat ON t.BranchId=cat.BranchId where\n"
//                        + "t.BranchId=b.BranchId and so.Status!='99' and   cat.CategoryId=t.CategoryId and SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(t.IssuedTime,so.StartTime))))\n"
//                        + ">cat.WaitTime AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "') AS WTExceptions "
//                        + " FROM ticket t INNER JOIN category cat ON cat.CategoryId = t.CategoryId "
//                        + " LEFT JOIN servingorder so ON t.TicketId = so.ticketId "
//                        + "INNER JOIN branch b on b.BranchId=cat.BranchId"
//                        + " WHERE  (Date IS NOT NULL) AND 1=1 ";
//
//                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
//                    qrl += "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
//                }
//
//                // AND t.Date >= '2018-03-01' AND t.Date <= '2018-03-28'       
//                qrl += "and so.Status!='99' GROUP BY cat.Category  ORDER BY Date, Category ASC";
//
//                /* String qrl = "SELECT Date, TotalTicketIssued, TotalTicketsServed, Category, AvgWaitingTime, AvgServiceTime, STExceptions, WTExceptions, BranchId\n"
//                        + "FROM CategorySummaryReport\n"
//                        + "WHERE  (Date IS NOT NULL) AND 1=1 ";
//
//                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
//                    qrl += "AND (Date >=CONVERT(Date, '" + startdateTxt + "', 102) AND Date <=CONVERT(Date, '" + enddateTxt + "', 102))";
//                }
//                qrl += "AND (BranchId = " + branch_id + ") ORDER BY Date,Category ASC";*/
//                Statement st1 = con.createStatement();
//                ResultSet rs1 = st1.executeQuery(qrl);
//
//                boolean val = rs1.next();
//
//                if (val == false) {
//
//                    if (request.getParameter("PdfView") != null) {
//
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        response.setContentType("application/pdf");
//                        response.setContentLength(aa.length);
//                        ServletOutputStream aas = response.getOutputStream();
//                        aas.write(aa, 0, aa.length);
//                        aas.flush();
//                        aas.close();
//
//                    } else if (request.getParameter("ExcelView") != null) {
//
//                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
//                        ByteArrayOutputStream os = new ByteArrayOutputStream();
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "categorysummary.xlsx");
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
//                        xlsxExporter.exportReport();
//                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
//                        response.setHeader("Content-Disposition", "attachment; filename=Categorysummary.xlsx");
//                        response.getOutputStream().write(os.toByteArray());
//                        response.getOutputStream().flush();
//                        response.getOutputStream().close();
//                        response.flushBuffer();
//                    } else if (request.getParameter("Send") != null) {
//
//                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
//                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        ByteArrayOutputStream baos = new ByteArrayOutputStream();
//                        JasperExportManager.exportReportToPdfStream(jasperPrint, baos);
//
//                        DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");
//
//                        boolean sessionDebug = false;
//
//                        Properties prop = System.getProperties();
//                        prop.put("mail.smtp.starttls.enable", "true");
//                        prop.put("mail.smtp.host", sCurrentLine_host);
//                        prop.put("mail.smtp.port", sCurrentLine_port);
//                        prop.put("mail.smtp.auth", "true");
//                        prop.put("mail.smtp.starttls.required", "true");
//                        java.security.Security.addProvider(new Provider());
//                        Session mailsession = Session.getDefaultInstance(prop, null);
//                        mailsession.setDebug(sessionDebug);
//                        Message msg = new MimeMessage(mailsession);
//
//                        MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
//                        helper.setTo(rc);
//
//                        InternetAddress[] CcAddress = getInternetAddresses(recievercc);
//                        msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
//                        helper.setFrom(sCurrentLine_email);
//                        helper.setSubject("Category Summary Report");
//                        String text = "Category Summary Report";
//                        String newline = "";
//                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {
//
//                            newline += sCurrentLine_txt_email + "\n";
//                            String newValue = newline.replace("REPORT_NAME", text);
//
//                            helper.setText(newValue, false);
//                        }
//
//                        helper.addAttachment("Category Summary Report.pdf", aAttachment);
//                        Transport transport = mailsession.getTransport("smtp");
//                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
//                        transport.sendMessage(msg, msg.getAllRecipients());
//                        transport.close();
//
//                        // response.sendRedirect("index.jsp?msg=" + msgs);
//                    }
//
//                } else {
//                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
//                    JRDesignQuery query = new JRDesignQuery();
//                    query.setText(qrl);
//                    jd.setQuery(query);
//                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
//                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
//
//                    if (request.getParameter("PdfView") != null) {
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        response.setContentType("application/pdf");
//                        response.setContentLength(aa.length);
//                        ServletOutputStream aas = response.getOutputStream();
//                        aas.write(aa, 0, aa.length);
//                        aas.flush();
//                        aas.close();
//                    } else if (request.getParameter("ExcelView") != null) {
//
//                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
//                        ByteArrayOutputStream os = new ByteArrayOutputStream();
//                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "categorysummary.xlsx");
//                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
//                        xlsxExporter.exportReport();
//                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
//                        response.setHeader("Content-Disposition", "attachment; filename=Categorysummary.xlsx");
//                        response.getOutputStream().write(os.toByteArray());
//                        response.getOutputStream().flush();
//                        response.getOutputStream().close();
//                        response.flushBuffer();
//                    } else if (request.getParameter("Send") != null) {
//
//                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
//                        ByteArrayOutputStream baos = new ByteArrayOutputStream();
//                        JasperExportManager.exportReportToPdfStream(jasperPrint, baos);
//
//                        DataSource aAttachment = new ByteArrayDataSource(baos.toByteArray(), "application/pdf");
//
//                        boolean sessionDebug = false;
//
//                        Properties prop = System.getProperties();
//                        prop.put("mail.smtp.starttls.enable", "true");
//                        prop.put("mail.smtp.host", sCurrentLine_host);
//                        prop.put("mail.smtp.port", sCurrentLine_port);
//                        prop.put("mail.smtp.auth", "true");
//                        prop.put("mail.smtp.starttls.required", "true");
//                        java.security.Security.addProvider(new Provider());
//                        Session mailsession = Session.getDefaultInstance(prop, null);
//                        mailsession.setDebug(sessionDebug);
//                        Message msg = new MimeMessage(mailsession);
//
//                        MimeMessageHelper helper = new MimeMessageHelper((MimeMessage) msg, true, CharEncoding.UTF_8);
//                        helper.setTo(rc);
//
//                        InternetAddress[] CcAddress = getInternetAddresses(recievercc);
//                        msg.setRecipients(javax.mail.Message.RecipientType.CC, CcAddress);
//                        helper.setFrom(sCurrentLine_email);
//                        helper.setSubject("Category Summary Report");
//                        String text = "Category Summary Report";
//                        String newline = "";
//                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {
//
//                            newline += sCurrentLine_txt_email + "\n";
//                            String newValue = newline.replace("REPORT_NAME", text);
//
//                            helper.setText(newValue, false);
//                        }
//
//                        helper.addAttachment("Category Summary Report.pdf", aAttachment);
//                        Transport transport = mailsession.getTransport("smtp");
//                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
//                        transport.sendMessage(msg, msg.getAllRecipients());
//                        transport.close();
//
//                        //  response.sendRedirect("index.jsp?msg=" + msgs);
//                  }
                //}
            } else if (brad.equals("operatordetails")) {
                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "OperatorDetails.jrxml";
                String jrxmlFileempty = fileRoot + "emptyOperatorDetails.jrxml";

                String qrl = "SELECT u.Username, t.TicketNo, cou.CounterNo, cat.Category, so.StartTime, TIMEDIFF(so.EndTime,so.StartTime) AS ServiceTime, so.EndTime, t.Date, DATE_FORMAT(StartTime, '%Y-%m-%d') AS sts, DATE_FORMAT(EndTime, '%Y-%m-%d') AS ends  "
                        + "FROM users u "
                        + "INNER JOIN servingorder so  ON u.UserId = so.UserId "
                        + "INNER JOIN ticket t ON so.ticketId=t.TicketId "
                        + "INNER JOIN counter cou ON cou.CounterId= so.CounterId "
                        + "INNER JOIN category cat ON cat.CategoryId= t.CategoryId "
                        + "WHERE 1=1 ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += "AND t.Date >= '" + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";
                }
                // AND t.Date >= '2018-03-01' AND t.Date <= '2018-03-28'       
                qrl += " AND t.BranchId = " + branch_id + "  ORDER BY Date, Username ASC";

                /**
                 * String qrl = "SELECT TOP (1000) Date, Username, TicketNo,
                 * CounterNo, Category, CounterName, IssuedTime, StartTime, \n"
                 * + "CONVERT(varchar, StartTime, 108) AS sts, BranchId,
                 * ServiceTime, EndTime, CONVERT(varchar, EndTime, 108) \n" + "
                 * AS ends\n" + "FROM OperatorDetailReport\n" + "WHERE 1=1 "; if
                 * (!(startdateTxt == null || startdateTxt.isEmpty()) &&
                 * !(enddateTxt == null || enddateTxt.isEmpty())) { qrl += "AND
                 * (Date >=CONVERT(Date, '" + startdateTxt + "', 102) AND Date
                 * <=CONVERT(Date, '" + enddateTxt + "', 102))"; }
                 *
                 * qrl += " AND (BranchId =" + branch_id + ") ORDER BY
                 * Date,Username ASC";
                 */
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatordetails.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatordetails.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Operator Detail Report");
                        String text = "Operator Detail Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Detail Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                } else {
                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);
                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatordetails.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatordetails.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Operator Detail Report");
                        String text = "Operator Detail Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Detail Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        //  response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                }

            } else if (brad.equals("operatorattendance")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "rptOperatorAttendance.jrxml";
                String jrxmlFileempty = fileRoot + "emptyOperatorAttendance.jrxml";

                String qrl = " SELECT * FROM ( SELECT u.UserId, u.Username, TIME(opl.LogInTime) AS LogInTime, TIME(opl.LogOutTime) AS LogOutTime, TIME(opl.LogInTime) AS logt,  TIME(opl.LogOutTime) AS logouts, DATE_FORMAT(LogInTime, '%Y-%m-%d') AS date1,"
                        + " DATE_FORMAT(TIMEDIFF(opl.LogOutTime,opl.LogInTime), '%T') As TotalOperatingTime, "
                        + " (SELECT DATE_FORMAT(MAX(TIMEDIFF(oop.LogOutTime,oop.LogInTime)), '%T') AS LongestServTime FROM operationlogin oop WHERE oop.UserId = u.UserId) as LongestServTime "
                        + " FROM users u "
                        + " INNER JOIN operationlogin opl  ON u.UserId = opl.UserId "
                        + " WHERE  1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND LogInTime >= ' " + startdateTxt + "' AND LogOutTime <= '" + enddateTxt + " 23:59:59'";

                }

                qrl += " AND u.BranchId = " + branch_id + " ) AS Attendance WHERE LogInTime IS NOT NULL order by date1";

                /*   String qrl = "SELECT        Sttttp.Username, Sttttp.LogInTime, Sttttp.logt, Sttttp.logouts, Sttttp.LogOutTime,\n"
                        + " Sttttp.date1, Sttttp.UserId, Sttttp.TotalOperatingTime, Sttttp.LongestServTime, [User].BranchId\n"
                        + "FROM            (SELECT        TOP (1000) Username, LogInTime, CONVERT(varchar, LogInTime, 108) AS logt,\n "
                        + "CONVERT(varchar, LogOutTime, 108) AS logouts, LogOutTime, CONVERT(date, LogInTime) AS date1, UserId, TotalOperatingTime, \n"
                        + "                                                    LongestServTime\n"
                        + "                          FROM            OperatorAttendanceReport) AS Sttttp INNER JOIN\n"
                        + "                         [User] ON Sttttp.UserId = [User].UserId\n"
                        + "WHERE  1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND (LogInTime > CONVERT(DATETIME, '" + startdateTxt + "', 102)) and  (LogInTime < CONVERT(DATETIME, '" + enddateTxt + "', 102))";

                }
                qrl += "AND([User].BranchId = " + branch_id + ")";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorattendance.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorattendance.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Operator Attendance Report");
                        String text = "Operator Attendance Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Attendance Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorattendance.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorattendance.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Operator Attendance Report");
                        String text = "Operator Attendance Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Attendance Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

            } else if (brad.equals("detailedoperatorattendance")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "rptDetailedOperatorAttendance.jrxml";
                String jrxmlFileempty = fileRoot + "emptyDetailedoperatorattendance.jrxml";

                String qrl = "SELECT u.UserId, u.Username,cat.Category, TIME(opl.LogInTime) AS LogInTime, TIME(opl.LogOutTime) AS LogOutTime, TIME(opl.LogInTime) AS logt,  TIME(opl.LogOutTime) AS logouts, DATE_FORMAT(LogInTime, '%Y-%m-%d') AS date1,"
                        + " DATE_FORMAT(TIMEDIFF(opl.LogOutTime,opl.LogInTime), '%T') As TotalOperatingTime, "
                        + " (SELECT DATE_FORMAT(MAX(TIMEDIFF(oop.LogOutTime,oop.LogInTime)), '%T') AS LongestServTime FROM operationlogin oop WHERE oop.UserId = u.UserId) as LongestServTime "
                        + " FROM users u "
                        + " INNER JOIN operationlogin opl  ON u.UserId = opl.UserId "
                        + "inner join countercat c ON c.CounterId=opl.CounterId inner join category cat on cat.CategoryId= c.CategoryId"
                        + " WHERE  1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND LogInTime >= ' " + startdateTxt + "' AND LogOutTime <= '" + enddateTxt + " 23:59:59'";

                }

                qrl += " AND u.BranchId = " + branch_id + "  and LogInTime IS NOT NULL order by date1";

                /*   String qrl = "SELECT        Sttttp.Username, Sttttp.LogInTime, Sttttp.logt, Sttttp.logouts, Sttttp.LogOutTime,\n"
                        + " Sttttp.date1, Sttttp.UserId, Sttttp.TotalOperatingTime, Sttttp.LongestServTime, [User].BranchId\n"
                        + "FROM            (SELECT        TOP (1000) Username, LogInTime, CONVERT(varchar, LogInTime, 108) AS logt,\n "
                        + "CONVERT(varchar, LogOutTime, 108) AS logouts, LogOutTime, CONVERT(date, LogInTime) AS date1, UserId, TotalOperatingTime, \n"
                        + "                                                    LongestServTime\n"
                        + "                          FROM            OperatorAttendanceReport) AS Sttttp INNER JOIN\n"
                        + "                         [User] ON Sttttp.UserId = [User].UserId\n"
                        + "WHERE  1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND (LogInTime > CONVERT(DATETIME, '" + startdateTxt + "', 102)) and  (LogInTime < CONVERT(DATETIME, '" + enddateTxt + "', 102))";

                }
                qrl += "AND([User].BranchId = " + branch_id + ")";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorattendance.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorattendance.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Operator Attendance Report");
                        String text = "Operator Attendance Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Attendance Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorattendance.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorattendance.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Operator Attendance Report");
                        String text = "Operator Attendance Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Attendance Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

            } else if (brad.equals("operatorsummary")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "OperatorSummary_1.jrxml";
                String jrxmlFileempty = fileRoot + "emptyOperatorSummary_11.jrxml";

                String qrl = " SELECT t.Date, u.Username, cat.Category, COUNT(t.TicketNo) AS TotalticktetsServed , "
                        //                        + " TIME_FORMAT(SEC_TO_TIME(avg(timestampdiff(SECOND, so.StartTime, so.EndTime))),'%H:%i:%s') AS AvgServisTime, "
                        //                        + " TIME_FORMAT(TIMEDIFF(cat.ServiceTime, TIMEDIFF(so.EndTime,so.StartTime)),'%H:%i:%s') AS ServiceTimeExceptions "
                        + " TIME_FORMAT(SEC_TO_TIME(avg(ABS(TIME_TO_SEC(TIMEDIFF(so.StartTime,ifnull(so.EndTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end)))))),'%H:%i:%s') AS AvgServisTime, "
                        + "  TIME_FORMAT(SEC_TO_TIME(ABS(TIME_TO_SEC(TIMEDIFF(cat.ServiceTime, TIMEDIFF(ifnull(so.EndTime,case t.Date when t.Date = curdate() then curtime() else '23:59:59' end),so.StartTime))))),'%H:%i:%s') AS ServiceTimeExceptions ,"
                        + "    TIME_FORMAT(SEC_TO_TIME(sum(ABS(TIME_TO_SEC(TIMEDIFF(so.StartTime,ifnull(so.EndTime,case t.Date when t.Date = curdate()"
                        + "  then curtime() else '23:59:59' end)))))),'%H:%i:%s') AS totalServiceTime "//newly added
                        + " FROM users u "
                        + " INNER JOIN servingorder so ON u.UserId = so.UserId "
                        + " INNER JOIN ticket t ON so.ticketId = t.TicketId "
                        + " INNER JOIN category cat ON cat.CategoryId = t.CategoryId "
                        + " WHERE t.Status= 4 ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND t.Date >= ' " + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";

                }
//group by added t.date
                qrl += " AND t.BranchId = " + branch_id + " GROUP BY cat.Category,t.Date ";

                /* String qrl = "SELECT  OperatorSummaryReport.AvgServisTime, OperatorSummaryReport.Date, \n"
                        + "OperatorSummaryReport.TotalticktetsServed, OperatorSummaryReport.BranchId, OperatorSummaryReport.Category, \n"
                        + "   OperatorSummaryReport.ServiceTimeExceptions, [User].Username\n"
                        + "FROM   OperatorSummaryReport INNER JOIN\n"
                        + "  [User] ON OperatorSummaryReport.UserId = [User].UserId\n"
                        + "WHERE    1=1  ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND (OperatorSummaryReport.Date >= CONVERT(DATETIME, '" + startdateTxt + "', 102)) AND (OperatorSummaryReport.Date <= CONVERT(DATETIME, '" + enddateTxt + "', 102))";

                }
                qrl += "AND(OperatorSummaryReport.BranchId = " + branch_id + ")";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {
                        //response.sendRedirect("ttt.jsp");
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorsummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorsummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Operator Summary Report");
                        String text = "Operator Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorsummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorsummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Operator Summary Report");
                        String text = "Operator Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

                //  }
            } else if (brad.equals("operatorattendanceconsolidate")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "OperatorConsolidateAttendance.jrxml";
                String jrxmlFileempty = fileRoot + "emptyOperatorConsolidateAttendance.jrxml";

                String qrl = "SELECT so.userid,u.username,b.Branch,COUNT(so.ticketid) totalticketserved,t.Date,\n"
                        + " (SELECT COUNT(op.operationloginid) from operationlogin op where op.UserId=u.UserId AND DATE(op.LogInTime) >= ' " + startdateTxt + "' AND DATE(op.LogOutTime) <= '" + enddateTxt + "') as loginhits,\n"
                        + " (SELECT COUNT(op.operationloginid) from operationlogin op where op.UserId=u.UserId and op.LogOutTime<>'' AND DATE(op.LogInTime) >= ' " + startdateTxt + "' AND DATE(op.LogOutTime) <= '" + enddateTxt + "') as logouthits, \n"
                        + " (SELECT SEC_TO_TIME(max(ABS(TIME_TO_SEC(TIMEDIFF(op.LogInTime,op.LogOutTime))))) \n"
                        + " from operationlogin op where op.UserId=u.UserId and op.LogOutTime<>'' AND DATE(op.LogInTime) >= ' " + startdateTxt + "' AND DATE(op.LogOutTime) <= '" + enddateTxt + "' ) as maxservicetime,\n"
                        + " TIME_FORMAT(SEC_TO_TIME(avg(timestampdiff(SECOND, so.StartTime, so.EndTime))),'%H:%i:%s') AS AvgServiceTime \n"
                        + " from users u inner join servingorder so on u.UserId=so.UserId inner join ticket t on t.TicketId=so.ticketId inner join branch b on b.BranchId=t.BranchId where so.Status=4 ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND t.Date >= ' " + startdateTxt + "' AND t.Date <= '" + enddateTxt + "'";

                }

                qrl += " GROUP BY u.UserId";

                /* String qrl = "SELECT  OperatorSummaryReport.AvgServisTime, OperatorSummaryReport.Date, \n"
                        + "OperatorSummaryReport.TotalticktetsServed, OperatorSummaryReport.BranchId, OperatorSummaryReport.Category, \n"
                        + "   OperatorSummaryReport.ServiceTimeExceptions, [User].Username\n"
                        + "FROM   OperatorSummaryReport INNER JOIN\n"
                        + "  [User] ON OperatorSummaryReport.UserId = [User].UserId\n"
                        + "WHERE    1=1  ";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND (OperatorSummaryReport.Date >= CONVERT(DATETIME, '" + startdateTxt + "', 102)) AND (OperatorSummaryReport.Date <= CONVERT(DATETIME, '" + enddateTxt + "', 102))";

                }
                qrl += "AND(OperatorSummaryReport.BranchId = " + branch_id + ")";*/
                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {
                        //response.sendRedirect("ttt.jsp");
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorsummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorsummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Operator Summary Report");
                        String text = "Operator Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorsummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorsummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Operator Summary Report");
                        String text = "Operator Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

                //  }
            } else if (brad.equals("documentdetails")) {

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "DocumentDetails.jrxml";
                String jrxmlFileempty = fileRoot + "CategorysSmmary.jrxml";

                String qrl = "SELECT d.id,CAST(d.AddedTime as DATE) as AddedTime,d.AddedTime as AddedDateTime,d.UpdatedTime as UpTime,b.branch,d.ticketid as Tickid,t.TicketNo,c.CategoryId,c.Category,d.status as DocStatus,d.DocumentNo,d.deedno FROM document d"
                        + " inner join ticket t on t.TicketId=d.TicketId inner join category c on c.CategoryId=t.CategoryId "
                        + "inner join branch b on b.BranchId= t.BranchId where 1=1";

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND  AddedTime >= '" + startdateTxt + "' AND  AddedTime <= '" + enddateTxt + "'";

                }

                qrl += " AND b.BranchId = " + branch_id + "";

                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {
                        //response.sendRedirect("ttt.jsp");
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorsummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorsummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Operator Summary Report");
                        String text = "Operator Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "operatorsummary.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=Operatorsummary.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Operator Summary Report");
                        String text = "Operator Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Operator Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

                //  }
            } else if (brad.equals("feedbacksummaryRpt")) {

                System.out.println("feedbacksummaryRpt");
                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "feedbacksummaryreport.jrxml";
                String jrxmlFileempty11 = fileRoot + "emptyBranchPerfomance_3.jrxml";
                // String jrxmlFileempty = fileRoot + "feedbackEmptyReport.jrxml";

                System.out.println("ttttttttttttt----" + jrxmlFileempty11 + "____" + startdateTxt + "--" + enddateTxt);

                String qrl = " SELECT  cc.CounterNo as counterNo,fm.displayName as feedback,count(f.id) as total, "
                        + " (select count(f.id) from feedback f LEFT JOIN counter c on c.CounterId= f.counterId "
                        + " where "
                        + " c.CounterId = cc.CounterId and "
                        + " c.BranchId= " + branch_id
                        + " and "
                        + " f.dateTime >= '" + startdateTxt + "' and "
                        + " f.dateTime <= '" + enddateTxt + "' )"
                        + " as totalAll "
                        + "from feedback f "
                        + " LEFT JOIN feedbackmodal fm on f.modalId=fm.id "
                        + " LEFT JOIN counter cc on cc.CounterId= f.counterId "
                        + " where "
                        + " cc.BranchId= " + branch_id;
                //  + " and "
                // + " f.dateTime >='" + startdateTxt + "' and "
                // + "  f.dateTime <= '" + enddateTxt + "' )"
                // + " group by fm.displayName,cc.CounterId ";

                //  qrl += " where b.BranchId = " + branch_id + "";
                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND  f.dateTime >= '" + startdateTxt + "' AND   f.dateTime <= '" + enddateTxt + "'";

                }
                qrl += " group by fm.displayName,cc.CounterId order by cc.CounterNo ";

                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {
                    System.out.println("A");
                    if (request.getParameter("PdfView") != null) {
                        System.out.println("pdf A");
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {
                        //response.sendRedirect("ttt.jsp");
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "feedbacksummaryreport.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=feedbacksummaryreport.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty11);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("feedbacksummaryreport");
                        String text = "feedbacksummaryreport";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("feedbacksummaryreport.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);

                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);

                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "feedbacksummaryreport.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=feedbacksummaryreport.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Feedback Summary Report");
                        String text = "Feedback Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Feedback Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

            } else if (brad.equals("feedbackcountersummaryRpt")) {
                System.out.println("AA");
                System.out.println("feedbackcountersummaryRpt");

                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "feedbackcountersummary.jrxml";
                String jrxmlFileempty = fileRoot + "emptyBranchPerfomance_2.jrxml";
                String qrl = " SELECT  cc.CounterNo as counterNo,fm.displayName as feedback,count(f.id) as total, "
                        + " (select count(f.id) from feedback f LEFT JOIN counter c on c.CounterId= f.counterId "
                        + " where "
                        + " c.CounterId = cc.CounterId and "
                        + " c.BranchId= " + branch_id
                        + " and "
                        + " f.dateTime >= '" + startdateTxt + "' and "
                        + " f.dateTime <= '" + enddateTxt + "' )"
                        + " as totalAll "
                        + "from feedback f "
                        + " LEFT JOIN feedbackmodal fm on f.modalId=fm.id "
                        + " LEFT JOIN counter cc on cc.CounterId= f.counterId "
                        + " where "
                        + " cc.BranchId= " + branch_id
                        + " and cc.CounterId= " + counter_id;

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND  f.dateTime >= '" + startdateTxt + "' AND   f.dateTime <= '" + enddateTxt + "'";

                }
                qrl += " group by fm.displayName,cc.CounterId order by cc.CounterNo ";

                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {

                    if (request.getParameter("PdfView") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {
                        //response.sendRedirect("ttt.jsp");
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "feedbackcountersummaryRpt.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=feedbackcountersummaryRpt.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Feedback Counter Summary Report");
                        String text = "Feedback Counter Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Feedback counter Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "FeedbackCounterSummaryReport.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=FeedbackCounterSummaryReport.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Feedback Counter Summary Report");
                        String text = "Feedback Counter Summary Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Feedback Counter Summary Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }

            } else if (brad.equals("feedbackdetailedRpt")) {
                System.out.println("feedbackdetailedRpt");
                String fileRoot = getServletContext().getRealPath("/");
                String jrxmlFile = fileRoot + "feedbackdetailreport.jrxml";
                String jrxmlFileempty = fileRoot + "emptyBranchPerfomance_1.jrxml";

                String qrl = " SELECT  c.CounterNo as counterNo,"
                        + " fm.displayName as feedback,"
                        + " f.mobile as Mobile,date(f.dateTime) as Date "
                        + " ,time(f.dateTime) as Time "
                        + " from feedback f "
                        + " LEFT JOIN feedbackmodal fm on f.modalId=fm.id "
                        + " LEFT JOIN counter c on c.CounterId= f.counterId "
                        + " LEFT JOIN servingorder so ON f.servingOrderId=so.id "
                        + " LEFT JOIN ticket t ON t.TicketId = so.ticketId "
                        + " where "
                        + " c.BranchId= " + branch_id;

                if (!(startdateTxt == null || startdateTxt.isEmpty()) && !(enddateTxt == null || enddateTxt.isEmpty())) {
                    qrl += " AND  f.dateTime >= '" + startdateTxt + "' AND   f.dateTime <= '" + enddateTxt + "'";

                }
                qrl += " "
                        // + "group by fm.displayName,"
                        + " order by c.CounterNo ";

                Statement st1 = con.createStatement();
                ResultSet rs1 = st1.executeQuery(qrl);

                boolean val = rs1.next();

                if (val == false) {
                    System.out.println("feedbackdetailedRpt empty");
                    if (request.getParameter("PdfView") != null) {
                        System.out.println("detailedRpt empty 2");
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();
                    } else if (request.getParameter("ExcelView") != null) {
                        //response.sendRedirect("ttt.jsp");
                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "feedbackdetailreport.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});
                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=feedbackdetailreport.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
                    } else if (request.getParameter("Send") != null) {

                        JasperReport jasperReport = JasperCompileManager.compileReport(jrxmlFileempty);
                        JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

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
                        helper.setSubject("Feedback Detail Report");
                        String text = "Feedback Detail Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Feedback Detail Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }

                } else {

                    JasperDesign jd = JRXmlLoader.load(jrxmlFile);

                    JRDesignQuery query = new JRDesignQuery();
                    query.setText(qrl);
                    jd.setQuery(query);
                    JasperReport jasperReport = JasperCompileManager.compileReport(jd);
                    JasperPrint jasperPrint = JasperFillManager.fillReport(jasperReport, params, con);

                    if (request.getParameter("PdfView") != null) {
                        byte[] aa = JasperExportManager.exportReportToPdf(jasperPrint);
                        response.setContentType("application/pdf");
                        response.setContentLength(aa.length);
                        ServletOutputStream aas = response.getOutputStream();
                        aas.write(aa, 0, aa.length);
                        aas.flush();
                        aas.close();

                    } else if (request.getParameter("ExcelView") != null) {

                        JRXlsxExporter xlsxExporter = new JRXlsxExporter();
                        ByteArrayOutputStream os = new ByteArrayOutputStream();
                        xlsxExporter.setParameter(JRExporterParameter.JASPER_PRINT, jasperPrint);
                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_FILE_NAME, "feedbackdetailreport.xlsx");
                        xlsxExporter.setParameter(JRExporterParameter.START_PAGE_INDEX, 0);
                        xlsxExporter.setParameter(JRXlsAbstractExporterParameter.SHEET_NAMES, new String[]{"page 1"});

                        xlsxExporter.setParameter(JRExporterParameter.OUTPUT_STREAM, os);

                        xlsxExporter.exportReport();
                        response.setContentType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
                        response.setHeader("Content-Disposition", "attachment; filename=feedbackdetailreport.xlsx");
                        response.getOutputStream().write(os.toByteArray());
                        response.getOutputStream().flush();
                        response.getOutputStream().close();
                        response.flushBuffer();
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
                        helper.setSubject("Feedback Detail Report");
                        String text = "Feedback Detail Report";
                        String newline = "";
                        while ((sCurrentLine_txt_email = email_txt_br.readLine()) != null) {

                            newline += sCurrentLine_txt_email + "\n";
                            String newValue = newline.replace("REPORT_NAME", text);

                            helper.setText(newValue, false);
                        }

                        helper.addAttachment("Feedback Detail Report.pdf", aAttachment);
                        Transport transport = mailsession.getTransport("smtp");
                        transport.connect(sCurrentLine_host, sCurrentLine_email, sCurrentLine_email_password);
                        transport.sendMessage(msg, msg.getAllRecipients());
                        transport.close();

                        // response.sendRedirect("index.jsp?msg=" + msgs);
                    }
                }
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    // <editor-fold defaultstate="collapsed" desc="HttpServlet methods. Click on the + sign on the left to edit the code.">
    /**
     * Handles the HTTP <code>GET</code> method.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        try {
            processRequest(request, response);
        } catch (SQLException ex) {
            //  Logger.getLogger(branchname.class.getName()).log(Level.SEVERE, null, ex);
        }
    }

    /**
     * Handles the HTTP <code>POST</code> method.
     *
     * @param request servlet request
     * @param response servlet response
     * @throws ServletException if a servlet-specific error occurs
     * @throws IOException if an I/O error occurs
     */
    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        try {
            processRequest(request, response);
        } catch (SQLException ex) {
            // Logger.getLogger(branchname.class.getName()).log(Level.SEVERE, null, ex);
        }
    }

    /**
     * Returns a short description of the servlet.
     *
     * @return a String containing servlet description
     */
    @Override
    public String getServletInfo() {
        return "Short description";
    }// </editor-fold>

    public static InternetAddress[] getInternetAddresses(String recipients) throws AddressException {
        ArrayList<String> recipientsArray = new ArrayList<String>();
        StringTokenizer st = new StringTokenizer(recipients, ",");

        while (st.hasMoreTokens()) {
            recipientsArray.add(st.nextToken());
        }

        int sizeTo = recipientsArray.size();
        InternetAddress[] ainternetaddress1 = new InternetAddress[sizeTo];
        for (int i = 0; i < sizeTo; i++) {
            ainternetaddress1[i] = new InternetAddress(recipientsArray.get(i).toString());
        }
        return ainternetaddress1;
    }

}

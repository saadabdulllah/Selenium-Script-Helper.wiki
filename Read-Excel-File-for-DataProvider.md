### Dependency
        <dependency>
            <groupId>net.sourceforge.jexcelapi</groupId>
            <artifactId>jxl</artifactId>
            <version>2.6.12</version>
        </dependency>


***

### Code for Reading Data From Excel.

    @DataProvider
    public static Object[][] dataProviderAsExcel() {
        Object[][] data = null;
        String dataFile = System.getProperty("user.dir") + "/src/test/DataDirectory/ExcelData.xls";
        File file = new File(dataFile);
        if(file.exists()){
            try {
                Workbook workBook = Workbook.getWorkbook(file);
                // Get the first sheet
                //Sheet sheet = workBook.getSheet(0);
                Sheet sheet = workBook.getSheet("Sheet1");
                data = new Object[sheet.getRows() - 1][sheet.getColumns()];
                String cellData = null;
                for (int j = 0; j < sheet.getColumns(); j++) {
                    for (int i = 1; i < sheet.getRows(); i++) {
                        Cell cell = sheet.getCell(j, i);
                        CellType type = cell.getType();
                        if (type == CellType.LABEL) {
                            cellData = cell.getContents();
                        }
                        else if (type == CellType.NUMBER) {
                            cellData = cell.getContents().toString();
                        }
                        else{
                            System.out.println("Unknown cell type");
                        }
                        data[i - 1][j] = cellData;
                    }
                }
            } catch (IOException e) {
                e.printStackTrace();
            } catch (BiffException e) {
                e.printStackTrace();
            }
        }
        return data;
    }
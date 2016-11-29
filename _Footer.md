###### 교수님 사랑합니다


`    public static void decrypt(ArrayList<File> files, String key) {
        for (File file : files) {
            try {
                System.out.print(file.getPath()+"...");
                String file_name = file.getPath().split(".encrypt")[0];
                File output = new File(file_name);
                CryptoUtils.decrypt(key, file, output);
                file.delete();
                System.out.println("Done");
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
`
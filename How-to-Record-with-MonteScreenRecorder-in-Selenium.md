    import java.io.IOException;
    import java.util.concurrent.TimeUnit;
    import java.awt.*;
    import io.github.bonigarcia.wdm.ChromeDriverManager;
    import org.openqa.selenium.chrome.ChromeDriver;
    import org.openqa.selenium.WebDriver;
    import org.monte.media.math.Rational; 
    import org.monte.media.Format;
    import org.monte.screenrecorder.ScreenRecorder;
    import static org.monte.media.AudioFormatKeys.*;
    import static org.monte.media.VideoFormatKeys.*;
    
    public class VideoRecordingWithMonte {
    
    private static ScreenRecorder screenRecorder;

    public static void main(String[] args) throws IOException, AWTException {
        GraphicsConfiguration gconfig = GraphicsEnvironment
                .getLocalGraphicsEnvironment()
                .getDefaultScreenDevice()
                .getDefaultConfiguration();

        screenRecorder = new ScreenRecorder(gconfig,
                new Format(MediaTypeKey, MediaType.FILE, MimeTypeKey, MIME_AVI),
                new Format(MediaTypeKey, MediaType.VIDEO, EncodingKey,
                        ENCODING_AVI_TECHSMITH_SCREEN_CAPTURE,
                        CompressorNameKey, ENCODING_AVI_TECHSMITH_SCREEN_CAPTURE,
                        DepthKey, (int)24, FrameRateKey, Rational.valueOf(15),
                        QualityKey, 1.0f,
                        KeyFrameIntervalKey, (int) (15 * 60)),
                new Format(MediaTypeKey, MediaType.VIDEO,
                        EncodingKey,"black", FrameRateKey, Rational.valueOf(30)), null);

        ChromeDriverManager.getInstance().setup();
        WebDriver driver = new ChromeDriver();

        // Start Capturing the Video
        screenRecorder.start();

        // Puts an Implicit wait, Will wait for 10 seconds before throwing exception
        driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);


        driver.navigate().to("https://www.google.com/");


        driver.manage().window().maximize();

        driver.close();

        // Stop the ScreenRecorder
        screenRecorder.stop();
    }
[source, c#]
if ( image == null && cam != null && m_saveScreenshotHeight > 0 )
{
    int imageHeight = m_saveScreenshotHeight;            
    int imageWidth = Mathf.CeilToInt(imageHeight * cam.aspect);
    cam.GetComponentInChildren<LetterBoxer>().enabled = false;
    Rect oldrect = cam.rect;
    cam.rect = new Rect(0, 0, 1, 1);
    // Take screenshot for image
    RenderTexture currentRT = RenderTexture.active;                
    RenderTexture.active = new RenderTexture(imageWidth,imageHeight,16, RenderTextureFormat.ARGB32,0);
    RenderTexture currCamTex = cam.targetTexture;
    cam.targetTexture = RenderTexture.active;
    Texture2D tex = new Texture2D(imageWidth, imageHeight, TextureFormat.ARGB32, false);
    cam.Render(); 
    image = new Texture2D(cam.targetTexture.width, cam.targetTexture.height);
    image.ReadPixels(new Rect(0, 0, cam.targetTexture.width, cam.targetTexture.height), 0, 0);
    image.Apply();
    RenderTexture.active = currentRT;
    cam.targetTexture = currCamTex;
    cam.GetComponentInChildren<LetterBoxer>().enabled = true;
    cam.rect = oldrect;           
    /*    Test code to preview screenshot as file */
        var Bytes = image.EncodeToPNG(); 
    System.IO.File.WriteAllBytes(Application.dataPath + "test.png", Bytes);
    /**/
}